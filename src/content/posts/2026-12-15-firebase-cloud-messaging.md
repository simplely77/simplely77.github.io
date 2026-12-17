---
title: "手机是怎么收到推送的？用 Go 和 FCM 发一条电影推荐"
slug: firebase-cloud-messaging
published: 2026-12-15
updated: 2026-12-17
category: 学习笔记
tags: ["Firebase", "FCM", "Go", "消息推送"]
description: "从 App 拿到 FCM Token 开始，看看服务端怎么找到这台手机、发出一条通知，以及点开通知后 App 怎么知道该搜哪部电影。"
draft: false
---

假设我在一款电影 App 里登录了账号，用户 ID 是 42。晚上八点，手机上弹出一条通知。

> **今晚看什么？**
>
> 试试《盗梦空间》，点击搜索片名

这时候我正在刷别的 App。电影 App 已经退到后台了，服务端怎么把这两行字送到我的手机上？

项目里用的是 Google 提供的推送服务 Firebase Cloud Messaging，简称 FCM。接入时我最想弄明白的是，**42 是我们自己数据库里的用户 ID，FCM 怎么知道 42 用的是哪台手机？**

它不知道。要把通知发到我的手机上，得从我白天登录 App 的时候说起。

## 一、服务端怎么找到我的手机？

App 接入 FCM 后，可以从 Firebase 的客户端 SDK 拿到一串字符串，叫 **FCM Registration Token**。为了方便，假设我手机上拿到的是 `token_A`。

我登录 App 后，客户端把 `token_A` 发给服务端。服务端从登录信息里取出我的用户 ID，把这两个值存到一起。等晚上要发通知的时候，服务端就知道该填什么了。

```text
登录时
手机 ── 登录凭证 + token_A ──▶ 服务端保存  42 → token_A

发通知时
服务端 ── token_A + 通知内容 ──▶ FCM ──▶ 手机
```

第一次接入时，很容易把这里的两个 Token 弄混。其实看它们分别交给谁就好理解了。

- **登录 Token** 交给自己的服务端，服务端用它确认“你是谁”。
- **FCM Token** 由服务端在发通知时交给 FCM，告诉它“发到哪儿”。

同一部手机上装了两个不同的 App，各有各的 FCM Token。就算还是原来的 App，卸载重装后 Token 也可能变。所以别拿它当永久的手机编号。

## 二、这个 FCM Token 从哪儿拿？

先在 [Firebase 控制台](https://console.firebase.google.com/) 创建或选择一个项目，把自己的 App 添加进去。假设 Android 和 iOS 都要接收通知，就在同一个项目里分别添加这两个应用。

### Android

用应用的 application ID 注册，下载 `google-services.json` 放到 App 模块里，配置 Google Services 插件并引入 `firebase-messaging`。

在使用 Token 注册的项目里，调用 `FirebaseMessaging.getInstance().getToken()` 可以异步取到当前 Token。还要在 `FirebaseMessagingService` 中实现 `onNewToken()`，这样 SDK 换了 Token，App 就能把新值告诉服务端。

Android 13 及以上还要申请 `POST_NOTIFICATIONS` 权限。**拿到了 Token 和用户允许弹通知是两件事。** 具体配置见 [Android 接入指南](https://firebase.google.com/docs/cloud-messaging/android/get-started)。

### iOS

用 Bundle ID 注册，把 `GoogleService-Info.plist` 加到对应的应用里，引入 Firebase Messaging 并初始化 Firebase。打开 Push Notifications 能力，申请通知权限并注册远程通知。

FCM 给 iPhone 推送消息要经过苹果的推送服务 APNs，所以还得在 Firebase 项目设置的 Cloud Messaging 页面上传 APNs 认证密钥。

设置好 Messaging 代理后，从 `messaging(_:didReceiveRegistrationToken:)` 回调里取 FCM Token。苹果也会给 App 一个 APNs Device Token。传给 Go 服务时，记得选 Firebase 回调里的 FCM Token。具体配置见 [Apple 平台接入指南](https://firebase.google.com/docs/cloud-messaging/ios/get-started)。

## 三、手机和平板都登录了，哪台会响？

回到用户 42。手机拿到 Token 并且用户登录后，App 调用一次设备同步接口。省略登录凭证等请求头，请求体大概长这样。

```json
{
  "fcmToken": "token_A",
  "timezone": "Asia/Shanghai",
  "permissionGranted": true
}
```

除了 Token，我们还要两个值。`timezone` 用来算用户当地的晚上八点，`permissionGranted` 表示上次检查时，手机系统是否允许这个 App 发通知。

App 里还有个账号通知总开关。比如我允许这个 App 发通知，又在 App 里把提醒关了，那服务端就应该跳过我。**项目里只有 App 开关和系统权限都打开，才会发这类通知。**

现在我又在平板上登录了同一个账号。手机和平板会一起响吗？

我们项目里，一个账号只保留最后一次同步的设备，一个 Token 也只绑定一个账号。假设两台设备都允许通知，按下面的顺序操作。

| 我做了什么 | 服务端保存的关系 | 给用户 42 发通知时 |
| --- | --- | --- |
| 在手机上登录，手机上报 `token_A` | 42 → A | 发给手机 |
| 在平板上登录，平板上报 `token_B` | 42 → B | 只发给平板 |
| 手机上 Token 刷新，又上报了 `token_C` | 42 → C | 又发回手机 |

注意最后一行。我没重新登录手机，只是手机又同步了一次。这里看的是**最后一次同步**的时间。这是项目自己定的规则。如果想让两台设备都收到，服务端可以把两条记录都留着，发送时分别取出两个 Token。

反过来，如果我在同一部手机上从账号 42 切到账号 99，手机的 FCM Token 可能根本没变。退出时要带上当前 Token，让服务端解除它和 42 的绑定。等 99 登录后再上报一遍，否则服务端怎么知道这台手机换人用了？

## 四、用 Go 发一条通知

服务端查到 Token 以后，发给 FCM 的内容可以分成三部分。

| Go 里的字段 | 这次填什么 | 用来做什么 |
| --- | --- | --- |
| `Token` | 手机上报的 FCM Token | 决定发给谁 |
| `Notification` | “今晚看什么？”和下面那行正文 | 给用户看 |
| `Data` | `landingType=search`、`title=盗梦空间` | 给 App 看，点击时用 |

下面写个能单独跑起来的小程序。先跳过登录、查数据库和定时任务，直接用测试手机的 Token。为了看清楚点击后怎么跳转，`Data` 里只保留搜索要用的两个字段。

### 准备服务端凭证

手机有了接收消息的 Token，服务端还要向 Google 证明自己有权发消息。

本地测试可以在 Firebase 控制台打开「项目设置 → 服务账号」，为测试项目生成并下载服务账号的 JSON 密钥文件。确认项目已经启用 Firebase Cloud Messaging API，服务账号也有发送权限。把文件放在代码仓库外，别打进 App，也别提交到 Git。其他配置方式见 [Firebase Admin SDK 接入指南](https://firebase.google.com/docs/admin/setup)。

### 运行示例

在空目录里执行下面两条命令。这里用的是项目里的依赖版本，示例在 Go 1.26.1 和 1.27.3 下都可以编译。

```bash
go mod init example.com/fcm-demo
go get firebase.google.com/go/v4@v4.20.0 golang.org/x/net@v0.57.0
```

把下面的代码保存为 `main.go`。先看 `sendMovie` 就够了，后面的 `main` 负责读取配置、创建客户端和检查发送结果。

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	firebase "firebase.google.com/go/v4"
	"firebase.google.com/go/v4/messaging"
)

func sendMovie(ctx context.Context, client *messaging.Client, token string) (string, error) {
	return client.Send(ctx, &messaging.Message{
		Token: token,
		Notification: &messaging.Notification{
			Title: "今晚看什么？",
			Body:  "试试《盗梦空间》，点击搜索片名",
		},
		Data: map[string]string{
			"landingType": "search",
			"title":       "盗梦空间",
		},
	})
}

func main() {
	token := os.Getenv("FCM_TOKEN")
	if token == "" {
		log.Fatal("请先设置测试手机的 FCM_TOKEN")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	app, err := firebase.NewApp(ctx, nil)
	if err != nil {
		log.Fatal("初始化 Firebase 失败，请检查项目配置")
	}
	client, err := app.Messaging(ctx)
	if err != nil {
		log.Fatal("请检查服务账号文件的路径和内容")
	}

	id, err := sendMovie(ctx, client, token)
	if messaging.IsUnregistered(err) {
		log.Fatal("这个 Token 已失效，请从手机重新获取")
	}
	if err != nil {
		log.Fatal("发送结果未确认，请检查项目、发送权限和网络")
	}
	fmt.Println("FCM 已接收这条消息", id)
}
```

把下面的路径换成刚下载的服务账号文件。用 Bash 或 Zsh 运行，提示输入时粘贴同一个 Firebase 项目下测试手机的真实 FCM Token，按回车。**这会实际发送一条通知**，可以先把 App 切到后台，方便看通知栏。

```bash
export GOOGLE_APPLICATION_CREDENTIALS="$HOME/.config/firebase/test-service-account.json"
printf '请输入测试手机的 FCM Token：'
read -rs FCM_TOKEN
printf '\n'
FCM_TOKEN="$FCM_TOKEN" go run .
unset FCM_TOKEN
```

程序成功时会打印类似 `projects/项目ID/messages/消息ID` 的结果。到这一步，只能确认 [FCM 接收了这次发送请求](https://firebase.google.com/docs/cloud-messaging/send/admin-sdk)。至于手机有没有弹出通知，得看手机。

实际服务在启动时创建一次 `client`，之后每次发消息都复用它。发送前再查一次用户当前的 Token 和开关，这样下午排好的一条通知，就能用上用户傍晚换手机后上报的新 Token。

## 五、点一下通知，怎么就跳到了搜索页？

再看一眼代码，里面有两个标题。

- `Notification.Title` 是“今晚看什么？”，用户在通知栏里看到的是它。
- `Data["title"]` 是“盗梦空间”，App 搜索时用的是它。

我点开通知，App 从点击回调里读出 `landingType`。看到值是 `search`，就打开搜索页，拿“盗梦空间”作为关键词发起搜索。以后文案改成“周末片单来了”，搜索逻辑也不用跟着改。

**跳到哪个页面，是客户端自己写的逻辑。** 如果 App 没有处理这两个字段，通知照样可以弹出来，点进去却可能只看到首页。

## 六、发了，手机没反应，先查哪儿？

我会先把 App 切到后台，用 Firebase 控制台的 **Send test message** 给这台手机当前的 Token 发一条测试通知。这样就暂时绕开了自己的 Go 服务。

| 看到的现象 | 我会先查什么 |
| --- | --- |
| 控制台发了也没弹 | Token 是不是这台手机最新的，系统通知权限开没开。Android 再看通知渠道，iOS 再看 APNs 密钥 |
| 控制台能发，Go 程序发不了 | 服务账号文件是否属于同一个测试项目，账号有没有发送权限 |
| Go 程序能发，定时推荐没收到 | 数据库里最后同步的是哪台设备、两个开关是否都开了、按上报的时区算是否已到晚上八点 |
| 后台能弹，打开 App 时却没弹 | [前台消息由 App 处理](https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type)，先看接收回调有没有被调用 |
| 点通知能进 App，却没搜到电影 | 先看点击回调里有没有片名。如果 App 是刚启动的，再看搜索页准备好之前，参数有没有被丢掉 |

最后还有个容易误删数据的地方。如果 FCM 返回 [`UNREGISTERED`](https://firebase.google.com/docs/cloud-messaging/error-codes)，说明这次用的 Token 已经失效。假设我发给 A，请求还没返回，手机就上报了新的 B。这时如果按用户 ID 直接删除整条记录，刚上报的 B 也没了。所以清理时要同时匹配用户 ID 和这次发送用的旧 Token。

> 本文记录的是项目正在使用的 FCM Registration Token 方式。Firebase 已将相关接口标记为弃用，新项目可以参考官方的 [FID 迁移说明](https://firebase.google.com/docs/cloud-messaging/migrate/tokens-to-fids)。
