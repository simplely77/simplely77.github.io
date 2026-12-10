---
title: "Linux 常用命令速查：附 macOS 对照与练习"
slug: linux-commands-macos
published: 2026-10-29
category: 学习笔记
tags: ["Linux","macOS","Shell","SSH"]
description: "从查找一份日志入手，对照 Linux 与 macOS 的文件、进程、服务和网络命令，附终端练习。"
draft: false
---

> 以 Ubuntu / Debian 为主要 Linux 示例，通用命令可在 macOS 终端练习；有差异的地方单独标注。命令中的路径和服务名是示例，先确认真实目标再执行。本文是命令参考，没有据此修改本机服务或定时任务。

## 1. 先认识目录与文件

所有路径从根目录 `/` 开始。`~` 代表当前用户家目录；`.` 是当前目录，`..` 是上一层目录。

| 路径 | 常见用途 |
| --- | --- |
| `/home/用户名` | Linux 普通用户的家目录；Mac 通常为 `/Users/用户名` |
| `/root` | Linux root 用户的家目录 |
| `/etc` | 系统和服务配置 |
| `/usr/bin`、`/usr/sbin` | 软件命令及管理程序 |
| `/usr/local`、`/opt` | 本地或额外安装的软件，具体取决于安装方式 |
| `/var/log` | 常见文件日志目录 |
| `/var/lib` | Linux 服务持久数据，例如数据库数据 |
| `/tmp`、`/run` | 临时文件；Linux `/run` 通常保存本次开机运行状态 |
| `/dev`、`/proc`、`/sys` | Linux 设备和内核接口；后两者通常不以同样形式存在于 Mac |
| `~/Library/Logs` | Mac 当前用户的部分应用日志 |
| `/Volumes` | Mac 常见的卷挂载位置 |

```bash
pwd                   # 当前目录
ls -lh                # 当前目录的详细列表，大小按易读单位显示
ls -la                # 包含隐藏文件
cd ..                 # 上一层目录
cd ~                  # 家目录
```

`ls -l` 每行开头：`d` 是目录，`-` 是普通文件，`l` 是符号链接。目录显示的 64B、128B 等不是里面全部文件的总大小；统计目录内容用 `du -sh`。

## 2. 文件操作与内容查找

先建一个独立练习目录。后面通用文件示例默认在这里执行；这段会创建或覆盖练习文件 `notes.txt`。

```bash
mkdir -p ~/command-lab
cd ~/command-lab
printf 'hello\nERROR demo\nhello\n' > notes.txt
cp -i notes.txt notes-copy.txt   # 存在同名目标时询问
mv -i notes-copy.txt renamed.txt
ls -lh
```

```bash
cat notes.txt                  # 适合短文本
less notes.txt                 # 分页，q 退出
head -n 10 notes.txt
tail -n 10 notes.txt
grep -n 'ERROR' notes.txt       # 匹配行及行号
grep -in 'error' notes.txt      # 忽略大小写
find . -type f -name '*.txt'    # 找普通文件；引号避免通配符被 shell 提前展开
find . -type d -name 'logs'     # 找目录
```

删除单个练习文件可用 `rm -i renamed.txt`，先确认提示。终端中的 `rm` 通常不经过回收站。

### 这次在 Mac 上遇到的日志查找问题

`~/Library/Logs/Google` 是目录，它下面还有 Android Studio 的版本目录。`app.log` 只是示例名称，并不保证存在。

```bash
ls -lh ~/Library/Logs/Google
find ~/Library/Logs/Google -type f -name '*.log'
```

先从结果取得真实文件路径，再用 `tail -n 50 '真实文件路径'`。路径含空格时加引号。`No such file or directory` 表示该路径不存在；不代表应用没有日志。

## 3. 用户与权限

```bash
whoami                 # 当前用户名
id                     # UID、GID 和所属组
ls -l notes.txt
chmod u+x check.sh     # 给自己创建的脚本添加执行权限；文件需先存在
sudo -l                # 查看当前账号被允许执行的 sudo 操作
```

例如 `-rwxr-xr--`：最前面是文件类型；后面三组分别属于所有者、所属组、其他用户。`r` 读、`w` 写、`x` 执行；对目录而言，`x` 主要表示能进入和访问目录内条目。

`chmod 644 文件` 常用于普通文件，`chmod 755 脚本或目录` 是另一种常见设置；不要对所有目录一律套用。`chown 用户:组 文件` 改变所有权，经常需要管理员权限。`sudo` 以被授权的身份执行命令，并不能修复所有类型的权限限制。

## 4. Shell、管道和环境变量

下面按 Bash / zsh 编写；Fish 用户可先进入 `zsh` 再练习。

```bash
echo "$PATH"                   # 命令搜索目录
command -v curl                 # 实际会找到哪个 curl
export APP_ENV=dev              # 当前 shell 及后续子进程的环境变量
echo "$APP_ENV"
grep 'hello' notes.txt | wc -l   # 把前一条的输出交给后一条
sort notes.txt | uniq -c        # 排序后统计相同行数
```

`>` 覆盖文件，`>>` 追加文件；`2>` 处理标准错误；`2>&1` 把标准错误指向当前标准输出的位置。

```bash
date >> demo.log
ls /不存在的演示路径 > result.log 2>&1
echo "$?"                      # 紧跟上一条命令查看退出码
```

退出码通常 `0` 为成功，非零为其他状态；具体含义看命令。例如 `grep` 没匹配到内容会返回 `1`，并非程序崩溃。`Ctrl+C` 请求中止前台程序；`less` 用 `q` 退出。

## 5. 软件安装

Ubuntu / Debian：下面需要管理员权限，安装操作会改变系统。

```bash
apt search nginx
apt show nginx
sudo apt update                # 更新软件包索引，不等于升级全部软件
sudo apt install nginx
dpkg -L nginx                  # 查看该软件包安装了哪些路径
```

Mac 的 Homebrew：

```bash
brew search nginx
brew info nginx
brew install nginx
brew list
```

`apt` 和 `brew` 不是同一套软件管理器；其他 Linux 发行版也可能使用 `dnf`、`pacman` 等。

## 6. 进程管理

```bash
ps aux                         # 查看进程
pgrep -fl java                 # 按进程名/命令行查找
top                            # 动态查看资源，q 退出
jobs -l                        # 仅当前 shell 管理的任务
```

Linux 通常可用 `top -o %CPU` 按 CPU 排序；Mac 用 `top -o cpu`。`top` 默认交互运行已经足够入门。

同一 Bash / zsh 终端内创建、查看和结束自己的演示进程：

```bash
sleep 3600 &
DEMO_PID=$!
echo "$DEMO_PID"
ps -p "$DEMO_PID" -o pid,ppid,user,etime,command
kill "$DEMO_PID"
```

`&` 放到后台，`$!` 是刚启动的后台进程 PID。`kill` 默认发 SIGTERM，请求退出；SIGKILL（`kill -9`）留到正常退出无效时。程序被服务管理器配置为持续运行时，杀掉进程后可能被重新拉起。

## 7. 服务管理

Ubuntu 的 systemd 示例：`ssh` 是 Ubuntu 上常见的 OpenSSH 服务名，需要该服务已经安装。以下 start/stop/restart/enable 会修改运行或启动状态。

```bash
systemctl status ssh           # 运行状态与近期信息
systemctl is-enabled ssh       # 是否设置为开机启用
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh      # 启用开机启动，本身不等于立即启动
```

Mac 使用 launchd / launchctl；Homebrew 安装的服务可用 brew services 管理：

```bash
launchctl list                 # 当前用户加载的任务
brew services list
brew services run nginx        # 已安装 nginx 时，立即运行，不注册登录启动
brew services start nginx      # 立即运行，并注册当前用户登录启动
brew services stop nginx
brew services restart nginx
```

`systemctl` 不适用于常规 macOS。Linux 的“系统开机启动”和 Mac 普通用户 Homebrew 服务的“登录后启动”也应区分。

## 8. 日志查看

Ubuntu 常见文件日志在 `/var/log`；是否存在 `syslog`、`auth.log` 取决于日志服务配置。

```bash
ls -lh /var/log
sudo journalctl -b                 # 本次开机
sudo journalctl -u ssh -n 50 --no-pager
sudo journalctl -u ssh -f           # 实时查看，Ctrl+C 退出
sudo journalctl --since '30 minutes ago'
sudo journalctl -k -b               # 本次开机内核日志
```

通用文件日志命令：先确认 `实际日志路径` 是一个存在的文件。

```bash
tail -n 50 '实际日志路径'
tail -f '实际日志路径'
less '实际日志路径'
grep -n 'ERROR' '实际日志路径'
```

Mac 的部分应用日志和系统统一日志：

```bash
ls -lh ~/Library/Logs
/usr/bin/log show --last 5m --style compact
/usr/bin/log show --last 30m --style compact --predicate 'process == "sshd"'
/usr/bin/log stream --style compact --predicate 'process == "sshd"'
```

`/usr/bin/log` 查询的是统一日志；不等于遍历所有应用的 `.log` 文件。某个过滤条件没有输出，只能说明当前查询没有匹配记录。

Docker 服务另用以下命令；需在对应 Compose 项目目录执行，并替换服务名：

```bash
docker compose ps
docker compose logs --tail 50 openldap
docker compose logs -f openldap
```

## 9. 网络与端口

Ubuntu / Linux：

```bash
ip -brief address
ip route
getent ahostsv4 example.com
sudo ss -lntup                 # 监听的 TCP/UDP socket 与进程
```

Mac：

```bash
networksetup -listallhardwareports
ifconfig
ipconfig getifaddr en0          # 先确认 en0 是要查看的网卡
route -n get default
scutil --dns
sudo lsof -nP -iTCP -sTCP:LISTEN
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

常用 DNS / HTTP 检查；`dig`、`curl`、`nc` 在部分 Linux 系统需要另装：

```bash
dig example.com
curl -I --connect-timeout 5 --max-time 15 https://example.com/
curl -v --connect-timeout 5 --max-time 15 https://example.com/
```

测试本机 8080 端口；只有存在对应监听服务时才预期成功。Linux 常见 OpenBSD netcat 用 `nc -vz -w 3 127.0.0.1 8080`，Mac 用：

```bash
nc -vz -G 3 127.0.0.1 8080
```

监听地址 `127.0.0.1` 只接受对应网络命名空间的本地连接；`0.0.0.0` 表示所有本地 IPv4 接口，实际能否从外部连接仍取决于防火墙、路由等。容器内的 `localhost` 指容器自己。

按 DNS → 路由 → TCP → TLS → HTTP 逐层判断，完整说明见：[网络排障实战：从 DNS 到 HTTP](/posts/network-troubleshooting-dns-to-http/)。

## 10. 磁盘与存储

```bash
df -h                          # 文件系统整体容量与剩余空间
du -sh .                       # 当前目录内容占用
du -sh ~/command-lab
```

只统计当前目录下一层，Linux 与 Mac 参数不同：

```bash
# Linux GNU du
du -h --max-depth=1 .
# macOS du
du -h -d 1 .
```

Linux 磁盘与挂载：

```bash
lsblk -f
findmnt
```

Mac：

```bash
diskutil list
diskutil info /
mount
```

`df` 看文件系统空间，`du` 遍历目录统计占用，两者可能受快照、已删除但仍被进程打开的文件、权限等因素影响而不一致。这里的 diskutil 示例只查询信息。

## 11. SSH 与远程文件传输

Linux 与 Mac 都可使用 OpenSSH。下面 `ubuntu@192.0.2.10` 是示例目标，必须替换为自己的用户名和真实地址；目标需要启用 SSH 并接受你的凭据。

```bash
ssh ubuntu@192.0.2.10
ssh ubuntu@192.0.2.10 'hostname; uptime'
scp ./notes.txt ubuntu@192.0.2.10:/tmp/
scp ubuntu@192.0.2.10:/tmp/notes.txt ./downloaded-notes.txt
```

登录后用 `exit` 退出。默认 SSH 端口为 22；自定义端口时，`ssh -p 2222` 与 `scp -P 2222` 大小写不同。首次连接应核对主机指纹。

## 12. 压缩、同步与备份

在练习目录执行，会创建练习文件和输出目录：

```bash
cd ~/command-lab
mkdir -p source restored backup
printf 'backup demo\n' > source/notes.txt
tar -czf source.tar.gz source   # 打包并 gzip 压缩
tar -tzf source.tar.gz          # 先查看包内路径
tar -xzf source.tar.gz -C restored
cat restored/source/notes.txt
```

解压可能覆盖目标目录下同名文件；练习用独立的 restored 目录。

```bash
rsync -avn source/ backup/     # -n：只预览
rsync -av source/ backup/      # 实际复制
```

`source/` 的尾部斜杠表示复制里面的内容。上述命令不使用 `--delete`，不会主动删除备份目录多出的文件，但可能更新同名文件。rsync 是同步工具，仍需版本保留策略才能防止误修改传播；Mac 完整系统备份可使用 Time Machine。

## 13. 脚本与定时任务

创建脚本；若使用 GNU/Linux 通常以 Bash 为例，Mac 上也可以执行：

```bash
cd ~/command-lab
nano check.sh
```

把以下内容保存进 `check.sh`：

```bash
#!/bin/bash
date
whoami
df -h /
uptime
```

nano：`Ctrl+O`、回车保存；`Ctrl+X` 退出。然后：

```bash
bash check.sh
chmod u+x check.sh
./check.sh
```

定时任务通用入门：下面先查看，编辑时只添加自己的练习行。

```bash
crontab -l                     # 没有 crontab 的提示可以是正常状态
EDITOR=nano crontab -e
```

下面是 **crontab 内容，不是直接输入终端的命令**：

```text
* * * * * /bin/date >> /tmp/command-lab-cron.log 2>&1
```

表示每分钟追加一次时间。五个字段依次是分钟、小时、日、月、星期；所有日历字段都是 `*` 表示每分钟。保存后到下一分钟可用 `tail /tmp/command-lab-cron.log` 查看。练习结束重新编辑，仅删除这条任务。调度环境的 PATH 与交互终端不同，因此程序使用绝对路径。

电脑睡眠时 cron 通常不会执行；Mac 更适合用 launchd 做长期任务，Linux systemd 也支持 timer。本文没有实际创建任何定时任务。

## 14. 常见报错与查帮助

| 提示 | 先检查什么 |
| --- | --- |
| `command not found` | 命令是否安装、PATH 是否包含其目录 |
| `No such file or directory` | 当前目录、路径拼写、目标是否存在 |
| `Is a directory` | 应该读取文件，却传入了目录 |
| `Permission denied` | 文件/目录权限、所属用户、执行权限 |
| `Address already in use` | 用 lsof 或 ss 找端口占用进程 |
| `Connection refused` | 目标地址/端口是否有服务监听，是否主动拒绝 |
| 连接超时 | 路由、防火墙、服务响应、目标地址 |
| `No space left on device` | df -h；Linux 也检查 df -i 的 inode 使用率 |

```bash
man ls                         # q 退出
man find
man launchctl                  # Mac
type cd                        # 判断是否是 shell 内建命令
command -v rsync
```

Linux 常见 `命令 --help`；Mac 自带 BSD 工具不一定支持相同长参数，优先看本机 `man`。`find`、`sed -i`、`date`、`du`、`top` 等尤其需要区分平台。

## 15. 最先练熟的命令

`pwd`、`ls -lh`、`find`、`grep`、`less`、`tail -f`、`ps aux`、`top`、`df -h`、`du -sh`、`curl -v`、`ssh`。

排障时先回答：我在哪个目录？文件真的存在吗？进程在运行吗？服务监听在哪？日志实际记录了什么？先根据输出判断，再决定是否重启或修改。

编辑器操作可继续看：[Vim 使用手册：从入门到高效编辑](/posts/vim-editing-guide/)。

## 16. SSH Config、密钥代理与远程任务实战

以下地址和容器名用于演示 SSH 配置和远程任务。

### 用别名保存连接参数

`~/.ssh/config` 保存在客户端。Host 是自己输入的别名，HostName 才是实际地址；别名无需登记 DNS。

```text
Host lab
    HostName 192.0.2.10
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

`ssh lab`、`scp` 和经 SSH 的 `rsync` 都可复用它。用下面命令只检查合并后的配置，不连接服务器：

```bash
ssh -G lab | awk '$1 ~ /^(hostname|user|port|identityfile)$/'
```

输出可能同时来自显式配置和默认值；列出 IdentityFile 不代表文件一定存在，更不代表认证已经成功。

### 上传、下载与同步

```bash
scp ./tool lab:/tmp/
scp lab:/tmp/task.log ./task.log
rsync -avn ./scripts/ lab:/tmp/scripts/
rsync -av ./scripts/ lab:/tmp/scripts/
ssh lab 'hostname'
```

`rsync -n` 先预览；源目录结尾的 `/` 表示同步目录内的内容。本例不使用 `--delete`。远程命令执行结束后，SSH 会自动退出。

### 单独编译 Go 工具，在正确环境运行

先确认目标系统和架构，再选择 GOOS、GOARCH。以下仅为无 CGO 依赖、目标 Linux amd64 的示例：

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o /tmp/tool ./cmd/tool
scp /tmp/tool lab:/tmp/
```

若目标是 ARM64，应使用对应架构。配置文件、网络地址、环境变量和外部依赖也必须在运行环境可用；单个二进制不等于完全没有运行依赖。配置只存在于容器时，可以把工具放入对应容器，再读取容器内配置。工具是否支持预览、limit 或 apply，应先看它自己的帮助，不能把某个工具的默认行为推广到所有工具。

### 退出 SSH 与任务生命周期

`&` 只表示后台运行，不能保证断线后继续。需要脱离交互终端时，可在远端使用：

```bash
nohup /tmp/tool > /tmp/tool.log 2>&1 < /dev/null &
```

`nohup` 处理挂断信号，重定向解除终端输入输出依赖；它不提供自动重启。容器中的一次性进程可用以下示例明确地后台启动：

```bash
docker exec -d CONTAINER sh -c '/tmp/tool > /tmp/tool.log 2>&1'
docker exec CONTAINER tail -n 50 /tmp/tool.log
```

CONTAINER 需替换为实际容器名。容器停止或重启会影响通过 exec 启动的进程；关闭客户端终端与停止容器是不同事件。不要据“退出时进程还在”推断它一定会长期运行。

### 私钥密码、ssh-agent 与 macOS 钥匙串

私钥密码用于本地解锁磁盘上的私钥，不是远端账号密码，也不会作为登录密码发给服务器。给现有私钥改密码不改变公钥：

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519
ssh-add -l
```

| 输出或操作 | 含义 |
| --- | --- |
| The agent has no identities. | 已连接 agent，但其中没有密钥 |
| Could not open a connection to your authentication agent. | 当前终端无法连接 agent |
| ssh-add -d 指定密钥 | 从 agent 移除，不删除磁盘私钥 |
| ssh-add -D | 清空 agent 中的密钥，不删除磁盘私钥 |

在支持 Apple 参数的 macOS ssh-add 中：

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
ssh-add -l
```

agent 负责使用已解锁密钥完成本地签名；钥匙串持久保存私钥密码。客户端配置中的 `AddKeysToAgent yes` 与 `UseKeychain yes` 可配合使用，后者属于 Apple 扩展。服务器保存公钥并验证签名，不需要接收客户端私钥。

这次练习里，`ssh-add -l` 显示 agent 为空。给私钥设置密码和把私钥加载进 agent 是两个独立步骤。

### ProxyJump、端口转发与 VPN

```text
Host internal-lab
    HostName 10.0.1.20
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    ProxyJump lab
```

客户端先连接 lab，再通过它访问目标 SSH 端口；仍需分别通过跳板机和目标机认证。私钥可以留在客户端，无需为此复制到跳板机或开启 ForwardAgent。

本地端口转发示例：

```bash
ssh -N -L 127.0.0.1:15432:127.0.0.1:5432 lab
```

本机连接 127.0.0.1:15432，访问的是 **lab 一侧** 的 127.0.0.1:5432；两个 `localhost` 所在位置不同。`-N` 不执行远程命令。VPN 通常通过虚拟接口和路由覆盖被配置的网络范围；ProxyJump 主要服务于指定 SSH 连接，不等于让所有应用进入整个内网。

### 按报错定位，避免逐行研究全部握手日志

| 错误 | 优先检查 |
| --- | --- |
| Could not resolve hostname | 别名、真实域名、DNS |
| Connection timed out | 地址、路由、防火墙、安全组、回程路径 |
| Connection refused | 端口监听或主动拒绝 |
| Permission denied (publickey) | 用户、所选密钥、authorized\_keys 与权限 |
| Too many authentication failures | agent 提供过多密钥；检查 IdentityFile 和 IdentitiesOnly |
| REMOTE HOST IDENTIFICATION HAS CHANGED | 先核对服务器指纹变更原因，再处理旧记录 |

`ssh -v lab` 可用于进一步定位连接和认证阶段；配置查看成功不等于网络连通。Host Key 变化时不要直接删除 known\_hosts 来消除提示。

**复习：** Host 与 HostName 有何不同？私钥密码和服务器密码分别保护什么？为什么退出 SSH、退出容器终端、重启容器不能混为一谈？ProxyJump 为什么不要求把私钥放到跳板机？
