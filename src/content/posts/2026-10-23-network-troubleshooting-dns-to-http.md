---
title: "网络排障实战：从 DNS 到 HTTP"
slug: network-troubleshooting-dns-to-http
published: 2026-10-23
category: 学习笔记
tags: ["网络排障","DNS","TLS","Multipass"]
description: "从一次虚拟机网络故障出发，用路由、抓包和握手结果逐层检查 DNS、TCP、TLS 和 HTTP。"
draft: false
---

> **核心原则：** 不要一上来就盯着“代理有没有开”。先固定测试条件，再沿 DNS → 路由 → TCP → TLS → HTTP 逐层定位。每一层只回答一个问题，并把“实际观察”“合理假设”和“尚未证明的结论”分开记录。

## 一、本次故障与恢复过程

本次排障涉及 macOS、Clash Verge、Multipass/QEMU 和 Ubuntu 虚拟机。

故障中的核心现象：

- 虚拟机里的请求出现 `no route` 一类错误；
- 抓包时没有看到预期的 `Flags [S]` 或 `Flags [S.]`；
- 抓到的却是 `192.168.252.1` 与旧虚拟机 `192.168.252.2:22` 之间的 `Flags [P.]`、`Flags [.]`；
- 多次重启仍没有快速定位，最后删除旧实例，并使用本地缓存镜像创建了新实例 `net-lab`。

结合当时的 Multipass 日志和随后检查到的运行状态，过程可还原为：

1. 旧实例 `ubuntu` 在 10:53 从暂停快照恢复时，QEMU 报过 `Error -1 while loading VM state`。
2. 10:55 改为正常启动，Multipass 等到了 SSH。
3. 15:21 重启；15:22 关机；15:23 再次启动并等到 SSH。
4. 15:43 旧实例被删除并清理（purge）。
5. 15:48 使用本地缓存的 Ubuntu 24.04 ARM64 镜像创建 `net-lab`，配置为 2 CPU、2 GiB 内存、10 GiB 磁盘。
6. 15:48:46 Multipass 建立了新实例的 SSH 控制连接。
7. 检查时 `net-lab` 地址为 `192.168.252.3/24`，默认路由和 DNS 都指向 `192.168.252.1`，基本网络路径已经恢复。

> **恢复可用不等于找到根因。** 旧实例确实出现过快照恢复错误，也确实出现过 `no route`；但 Clash TUN、guest 路由、抓包接口和抓包时机都可能影响观察结果。现有证据不足以证明唯一根因。

## 二、先固定测试条件

后续所有步骤都使用同一个域名、同一个解析结果和同一个端口。不要把 `example.com` 与历史固定 IP 混用，因为域名解析结果可能变化，也可能在 Clash Fake-IP 模式下得到合成地址。

在 **Ubuntu guest** 中先执行：

```bash
export TARGET_HOST=example.com
export TARGET_PORT=443
export TARGET_URL="https://${TARGET_HOST}/"

TARGET_IP="$(getent ahostsv4 "$TARGET_HOST" | awk 'NR == 1 {print $1}')"
test -n "$TARGET_IP" || { echo "DNS 解析失败：$TARGET_HOST"; exit 1; }
export TARGET_IP

printf 'time=%s\nhost=%s\ntarget=%s\nip=%s\nport=%s\n' \
  "$(date -Is)" "$(hostname)" "$TARGET_HOST" "$TARGET_IP" "$TARGET_PORT"
```

**预期输出：** `TARGET_IP` 非空，并打印测试时间、执行主机、域名、目标 IP 和端口。

**异常表现：** `DNS 解析失败`，或得到与预期网络模式不符的地址。

**下一步：** 解析失败时停在 DNS 层；不要继续用手写 IP 测试。若地址位于 `198.18.0.0/16`，先按 Fake-IP 解释，不要把它直接当作网站真实公网 IP。

> 下面命令均默认在同一 shell 中执行，以复用 `TARGET_HOST`、`TARGET_IP`、`TARGET_PORT` 和 `TARGET_URL`。

## 三、五层网络排障 SOP

### 1. DNS：域名解析成了什么

在 **Ubuntu guest** 中：

```bash
resolvectl status
getent ahostsv4 "$TARGET_HOST"
```

在 **macOS host** 中：

```bash
scutil --dns
dig +short example.com
```

**预期输出：**

- guest 中能看到 DNS 服务器、对应网卡和默认 DNS 路由；
- `getent` 至少返回一个 IPv4 地址；
- 本次恢复后的 `net-lab` 中，DNS 指向 `192.168.252.1`，即 Multipass 共享网络网关。

**异常表现：** 无解析结果、解析超时、DNS 服务器不可达，或 host 与 guest 的结果明显不同。

**下一步：** 先检查 guest 的 DNS 配置、`systemd-resolved` 状态和网关连通性。若结果是 `198.18.x.x`，转到“Clash TUN 与 Fake-IP”一节确认 DNS 响应和后续路由是否进入同一条处理链。

### 2. 路由：这个 IP 往哪里走

在 **Ubuntu guest** 中：

```bash
ip -brief address
ip route
ip route get "$TARGET_IP"
```

在 **macOS host** 中，把 guest 打印出的目标 IP 粘贴进 `TARGET_IP`：

```bash
TARGET_IP='<从 guest 复制的目标 IP>'
netstat -rn -f inet
route -n get "$TARGET_IP"
```

**预期输出：**

- guest 网卡为 `UP` 且获得地址；
- 存在默认路由；
- `ip route get` 返回出口网卡、源地址和下一跳；
- 本次恢复后的关键输出为 `enp0s1 UP 192.168.252.3/24` 和 `default via 192.168.252.1 dev enp0s1`。

**异常表现：** `Network is unreachable`、`No route to host`、没有默认路由、网卡未启用或未获得地址。

**下一步：** 停在路由层，检查地址、网关、路由和 Multipass 网络状态。路由不存在时，目标 TCP SYN 通常不会生成，不应继续分析 TLS 或 HTTP。

### 3. TCP：能不能与同一个目标 IP 建立连接

```bash
nc -vz -w 5 "$TARGET_IP" "$TARGET_PORT"
```

这一步直接连接前面固定的 `TARGET_IP`，避免 DNS 再次解析后换到另一个目标。

**预期输出：** `succeeded`、`open` 或其他明确表示连接成功的提示。这至少说明到该 IP 的路由可用，TCP 三次握手基本完成。

**异常表现与下一步：**

- `Connection refused`：数据包大概率到达了目标，但端口没有服务或被主动拒绝；确认端口与服务监听状态。
- 超时：可能是丢包、防火墙过滤、回程路由异常或目标选择错误；进入精确抓包。
- `No route to host` / `Network is unreachable`：返回路由层。

### 4. TLS：加密握手能不能完成

```bash
openssl s_client \
  -connect "${TARGET_IP}:${TARGET_PORT}" \
  -servername "$TARGET_HOST" \
  -brief </dev/null
```

`-connect` 继续使用固定 IP；`-servername` 发送原域名作为 SNI，适用于同一 IP 承载多个 HTTPS 网站的情况。

**预期输出：** 显示协商出的 TLS 版本、密码套件和证书信息，且没有握手失败。

**异常表现：** 证书校验问题、SNI 不匹配、协议版本不兼容、连接被中间设备重置或握手超时。

**下一步：** 如果 TCP 成功而 TLS 失败，检查系统时间、SNI、证书链、TLS 版本、代理中间人和证书信任配置。

### 5. HTTP：应用协议返回了什么

```bash
curl -v \
  --connect-timeout 5 \
  --resolve "${TARGET_HOST}:${TARGET_PORT}:${TARGET_IP}" \
  "$TARGET_URL"
```

`--resolve` 强制 curl 使用同一个 `TARGET_IP`，同时保留 URL 中的域名，因此 SNI 和 HTTP `Host` 仍然正确。

**预期输出：**

- `Trying ...` 指向固定的 `TARGET_IP`；
- `Connected to ...` 表示 TCP 已建立；
- 随后出现 TLS 协商信息；
- `< HTTP/... 200/301/403/500` 等状态行表示已经进入 HTTP 层。

**异常表现与下一步：**

- 停在 `Trying`：回到 TCP 和抓包检查；
- TCP 已连接但 TLS 报错：回到 TLS 层；
- 已收到 HTTP 状态码：DNS、路由、TCP、TLS 通常已走通，转向 URL、请求头、鉴权、反向代理和服务端逻辑。

> **判断顺序：** DNS 错先修 DNS；没有路由先修地址、网关和路由；TCP 失败再精确抓包；TCP 成功而 TLS 失败再查证书、时间、SNI 和代理；收到 HTTP 状态码后转向应用层。每次只改变一个变量，并记录修改前后的输出。

## 四、精确抓包：只验证一个明确假设

抓包前固定五项：**测试时间、发起位置、目标域名/IP、目标端口、抓包接口**。

### 在 guest 内观察目标 TCP

```bash
sudo tcpdump -nn -i enp0s1 \
  "host ${TARGET_IP} and tcp port ${TARGET_PORT}"
```

### 在 host 上观察 Multipass guest

先确认 guest 地址和 bridge 接口；本次示例分别为 `192.168.252.3` 和 `bridge102`：

```bash
export GUEST_IP=192.168.252.3
export TARGET_PORT=443

sudo tcpdump -nn -i bridge102 \
  "host ${GUEST_IP} and tcp port ${TARGET_PORT}"
```

随后在 guest 的另一个终端中只发起一次请求：

```bash
date -Is
curl -v \
  --connect-timeout 5 \
  --resolve "${TARGET_HOST}:${TARGET_PORT}:${TARGET_IP}" \
  "$TARGET_URL"
```

> **安全提醒：** 不要随意使用 `-A`、`-X`，也不要无目标地抓所有接口、所有流量；这些做法可能把 Cookie、Authorization 和其他敏感数据打印到终端或文件。

### 常见 TCP 标志

| tcpdump 标志 | 含义 |
| --- | --- |
| `Flags [S]` | SYN，发起 TCP 连接 |
| `Flags [S.]` | SYN + ACK，对方同意建立连接 |
| `Flags [.]` | ACK，确认收到数据 |
| `Flags [P.]` | PSH + ACK，已建立连接正在传输应用数据 |
| `Flags [F.]` | FIN + ACK，正常关闭连接 |
| `Flags [R]` / `Flags [R.]` | RST，连接被立即重置 |

### 本次抓包证据应如何解释

当时观察到：

```txt
192.168.252.1:51183 > 192.168.252.2:22  Flags [P.]
192.168.252.2:22 > 192.168.252.1:51183  Flags [P.]
双方随后以 Flags [.] 确认
```

这些包能证明：

- 当时 `192.168.252.1` 与旧 guest `192.168.252.2:22` 之间已有一条建立完成的 TCP 连接；
- 连接正在双向传输数据；
- 端口 22 表明它很可能是 Multipass 用来控制虚拟机的 SSH 流量。

这些包不能证明：

- 目标网站请求已经从 guest 发出；
- Clash 一定导致了故障；
- TCP 三次握手从未发生。

没有看到 `[S]` / `[S.]` 至少有三种可能：

1. 抓包开始时 SSH 连接早已建立，只看到了后续数据。
2. 抓错接口、主机、端口或流量方向，看到的是 Multipass 控制流量，而不是测试请求。
3. guest 在路由层已经报错，目标 TCP SYN 根本没有生成。

## 五、macOS 代理、Clash TUN、Fake-IP 与 Multipass

这几种“代理”不在同一层，不能只看一个 UI 开关。

### 1. macOS 系统代理

```bash
scutil --proxy
```

它提供给愿意读取系统代理配置的应用使用。浏览器和部分 GUI 应用通常会读取，命令行工具不一定读取。本次检查时，HTTP、HTTPS、SOCKS 和 PAC 系统代理均为关闭状态。

### 2. 环境变量代理

```bash
env | grep -iE '^(http|https|all|no)_proxy='
```

常见变量为 `HTTP_PROXY` / `http_proxy`、`HTTPS_PROXY` / `https_proxy`、`ALL_PROXY` / `all_proxy`、`NO_PROXY` / `no_proxy`。它们只影响当前进程及其子进程，不会自动写入 macOS 系统代理；具体支持和优先级取决于 curl、包管理器或语言 HTTP 库的实现。

临时绕过 curl 能识别的显式代理：

```bash
curl -v --noproxy '*' https://example.com/
```

这只能绕过 curl 的代理选择，不能绕过工作在更低 IP 层的 TUN。

### 3. Clash TUN

TUN 会创建虚拟网卡并修改路由，使不懂代理协议的应用也能把 IP 流量交给 Clash。

本次检查到的证据：

- Clash Verge 设置中 `enable_tun_mode: true`；
- macOS 系统代理设置为关闭；
- 生成配置使用 gVisor TUN；
- 路由表中存在经 `utun4`、下一跳 `198.18.0.1` 的路由。

因此，“系统代理关闭”与“TUN 正在工作”可以同时成立。这些证据说明 TUN 数据面存在，但不能单独证明它就是旧实例故障的根因。

### 4. Fake-IP

本机配置使用：

```yaml
enhanced-mode: fake-ip
fake-ip-range: 198.18.0.1/16
```

Fake-IP 模式下，Clash DNS 会先给域名返回合成地址，再在收到发往该地址的连接时还原域名并匹配规则。看到 `198.18.x.x` 时，不要把它当成网站真实公网 IP。

Fake-IP 要求 DNS 响应和后续流量进入同一套 Clash 处理链。如果 DNS 被接管但路由没有跟上，可能出现“解析有结果，但连接失败”的现象；是否属于本次旧实例故障仍需复现和对照证据。

### 5. Multipass guest 与 host 的关系

```txt
Ubuntu guest 192.168.252.3
        ↓ enp0s1
Multipass 网关 192.168.252.1 / bridge102
        ↓ macOS 转发 / NAT
物理网卡或 Clash TUN
        ↓
目标网络
```

guest 不会自动继承：

- macOS 系统代理设置；
- host shell 的 `HTTP_PROXY` 等环境变量；
- host 应用里的代理选择。

但 guest 流量在 host 转发/NAT 后，仍可能被 host 的 TUN 路由接管。是否接管取决于实时路由、TUN 配置、排除网段和实现细节，不能只凭 UI 开关推断。

## 六、证据、假设与尚未证明的结论

| 类型 | 内容 |
| --- | --- |
| 已证实 | 旧实例抓包中存在 `192.168.252.1 ↔ 192.168.252.2:22` 的 SSH 数据流。 |
| 已证实 | 抓到的 `[P.]` / `[.]` 是已建立连接的数据与确认，不是三次握手。 |
| 已证实 | 本次观察中，目标操作报 `no route`，且对应抓包中未看到目标 SYN/SYN-ACK。 |
| 已证实 | 旧实例 QEMU 从暂停状态恢复时出现过 VM state 加载错误。 |
| 已证实 | 旧实例经过重启、关机、再启动，最终被 purge。 |
| 已证实 | 新实例从本地缓存 Ubuntu 镜像创建；检查时默认路由与 DNS 正常。 |
| 已证实 | macOS 系统代理关闭，但 Clash TUN/Fake-IP 配置和 `utun4` 路由存在。 |
| 合理假设 | 抓包时看到的是 Multipass 控制 SSH，而不是目标网站请求。 |
| 合理假设 | 目标请求可能在 guest 路由层失败，因此根本没有生成 SYN。 |
| 合理假设 | 没看到 SSH 的 SYN 也可能只是因为抓包开始得太晚。 |
| 未证明 | Clash TUN 是旧实例故障的唯一根因。 |
| 未证明 | 删除实例是唯一修复方法；它只是这次最快恢复了可用环境。 |

> 网络排障最重要的记录习惯：把“我看到了什么”和“我认为为什么”分开写。

## 七、Multipass 常用安全操作

### 查看状态

```bash
multipass version
multipass get local.driver
multipass list
multipass info net-lab
```

### 进入实例或执行只读诊断

```bash
multipass shell net-lab
multipass exec net-lab -- ip route
```

### 普通重启

```bash
multipass restart net-lab
```

### 新建实验实例

```bash
multipass launch 24.04 \
  --name net-lab \
  --cpus 2 \
  --memory 2G \
  --disk 10G
```

本次日志显示 Multipass 命中了本地缓存镜像，因此没有必要手动寻找 qcow2 路径再直接启动 QEMU。由 Multipass 管理磁盘、cloud-init、网卡和 SSH 密钥更安全。

### 删除前先停机并确认实例名

```bash
multipass stop net-lab
multipass list
```

> `multipass delete` 和 `multipass purge` 会删除实例数据，属于破坏性操作。除非已确认不需要实例内文件，否则不要把它们当作第一排障手段。若问题能稳定复现，应优先保留失败实例，并创建干净实例做 A/B 对照。

## 八、后续练习

- 在 `net-lab` 内分别记录 DNS、路由、TCP、TLS、HTTP 五层的成功输出。
- 使用本 SOP 的固定目标变量，在 guest 的 `enp0s1` 和 host 的 `bridge102` 同时抓取同一次请求，对照数据包经过的接口。
- 分别在 Clash TUN 开、关时查看 `netstat -rn -f inet`，只比较路由差异，不先猜结论。
- 用 `curl --noproxy '*'` 验证“绕过应用代理但不能绕过 TUN”的区别。
- 下次发生 `no route` 时，先保存 `ip -brief address`、`ip route`、`ip route get "$TARGET_IP"`，再考虑重启或删除实例。
- 若问题能稳定复现，保留失败实例，创建第二个干净实例做 A/B 对照；不要先销毁唯一证据。

## 最后的方法论

> **固定测试条件，沿 DNS → 路由 → TCP → TLS → HTTP 逐层推进；抓包只验证明确假设；运行态证据优先于配置文件和 UI 开关；恢复可用与找到根因是两件事。**

## 九、HTTPS 证书、密钥协商与抓包的关系

### 先分清四种材料

| 材料 | 作用 |
| --- | --- |
| 受信任根 CA 证书 | 客户端验证证书链的信任依据 |
| 服务器证书及对应私钥 | 证书包含域名、公钥等；私钥用于证明持有者身份 |
| 双方临时密钥 | 在常见的 TLS 1.3 (EC)DHE 握手中建立共享秘密 |
| 派生出的流量密钥 | 对 HTTP 数据进行对称加密与完整性保护，两个方向分别使用相应密钥 |

HTTPS 是 HTTP over TLS，S 不是 SSH。SSH 是独立的 Secure Shell 协议，两者都涉及服务器身份验证、密钥协商与加密通信。SSH 常见的 known\_hosts 直接记录服务器 Host Key；HTTPS 通常通过 CA 证书链建立信任。SSH 也支持 CA，但不是日常 known\_hosts 用法的默认前提。

### 为什么在 Keychain 信任根证书后，内部网站不再警告

服务器通常提供网站证书和中间 CA 证书；客户端尝试把证书链连接到其信任的根。公司根 CA 原先不受信任时，证书链可能无法通过验证；安装并信任正确根证书后，支持该信任配置的客户端可以验证它签发的证书。

信任根 CA 后，仍需满足域名/SAN、有效期、签名、用途等要求；不同客户端采用的信任库与策略可能不同。自签名或私有 CA 证书也能参与加密，但加密成功和身份可信是两回事。

信任根证书后页面恢复，与证书链信任问题吻合。要定位具体缺了哪一环，还需要当时的错误码和服务器提供的证书链。

### TLS 怎样在不传输最终密钥的情况下加密

以下是常见 TLS 1.3 临时密钥交换的概念流程，不覆盖所有 PSK/恢复握手：

1. 客户端和服务器生成各自临时密钥，只交换公钥。
2. 各自用本地私钥与对方公钥计算相同共享秘密。
3. 服务器通过证书及握手签名把身份与本次握手绑定，客户端进行验证。
4. 使用共享秘密与握手上下文经 HKDF 派生密钥；握手保护和应用数据保护有各自的密钥阶段。
5. 使用 AES-GCM 或 ChaCha20-Poly1305 等算法加密应用数据并校验完整性。

传统 Diffie-Hellman 的小数值教学例子：公开 p=23、g=5；私有 a=6、b=15；交换 A=8、B=19；双方计算的共享值都是 2。真实连接不使用这组小数字；它只帮助理解“交换公钥、各自算出相同秘密”。证书私钥、临时私钥和最终流量密钥不是同一把钥匙。

### 为什么抓到了包，仍然看不到明文

| 观察方法 | 为什么能或不能看到 HTTP 明文 |
| --- | --- |
| 被动 tcpdump / Wireshark，没有额外密钥 | 捕获网络数据，没有会话密钥；通常只能观察连接元信息和密文 |
| 浏览器开发者工具 Network | 浏览器本身是 TLS 端点，可观察加密前、解密后的数据 |
| 服务器 TLS 终止程序 | 在端点解密后向应用交付明文；网卡抓包的位置仍可能在解密前 |
| HTTPS 解密代理 | 分别参与客户端侧和服务器侧两条 TLS 连接，各自拥有相应密钥 |
| 支持导出密钥的客户端配合 Wireshark | 通过客户端提供的会话密钥日志解密，不要求安装代理根证书 |

TLS 1.3 的证书等后续握手内容也受到加密保护，不能把“所有抓包都能直接看到服务器证书”当成通则。能看到哪些域名与握手信息还受版本和 ECH 等因素影响。

### 代理既没有真实服务器私钥，为什么还能读请求

```txt
浏览器 ← TLS 连接一 → 解密代理 ← TLS 连接二 → 真实服务器
```

对浏览器，代理扮演服务器；对真实服务器，代理扮演客户端。它解密第一段，再用另一套密钥加密第二段，响应反向处理。代理能读明文，是因为自己成为两条连接的端点，而不是破解了原来的 TLS。

解密代理通常用本地 CA 为目标域名签发证书，客户端接受该证书需要相应信任。根证书负责信任，不能单独用来解密既有流量。仅有真实服务器证书私钥，也不能一般性地事后解密采用临时密钥交换的流量。证书锁定的 App 还可能拒绝系统已信任的代理证书。

### 请求重放的学习边界

复制 HTTP 请求不代表可以长期重复使用：Cookie/Token、时间戳、nonce、签名与业务时间窗口可能使请求失效；高频重放还可能遇到限流。限流、幂等与时间窗口可以在自己控制的实验接口中观察。

**复习：** 根 CA、证书私钥、临时私钥、流量密钥分别做什么？为什么服务器应用能看到明文而服务器网卡抓包仍是密文？为什么代理无需窃取真实服务器私钥？为什么信任根证书不等于所有证书均可通过？
