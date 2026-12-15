---
title: "FCM 接入笔记：从设备注册到用 Go 发送第一条通知"
slug: firebase-cloud-messaging
published: 2026-12-15
category: 学习笔记
tags: ["Firebase", "FCM", "Go", "消息推送"]
description: "以一条读书会通知为例，梳理 Android 和 iOS 的注册流程、FID 与旧版 Token 的区别、Go 服务端发送、点击跳转和常见错误。"
draft: false
---

假设读书会更新了书单，想给用户 42 发一条提醒。他在手机和平板上都登录了，平板却关了通知。后端知道他的用户 ID，怎么让消息只出现在手机上？

接入 Firebase Cloud Messaging（FCM）时，我会先把问题拆成两步。业务服务根据账号、订阅和设备状态选出接收目标，再把目标和消息交给 FCM。**账号和安装实例之间的关系，需要应用自己维护。**

## 一、先弄清楚消息发给谁

同一个人在两台设备上安装同一个 App，通常会有两个安装实例。即使项目已经接入 Firebase 登录，也需要单独接入消息注册。

| 标识或凭证 | 它解决的问题 | 谁在使用 |
| --- | --- | --- |
| 业务用户 ID / Firebase Auth UID | 书单属于哪位用户 | 业务服务 |
| Firebase ID Token | 如何验证当前登录身份 | 使用 Firebase Auth 的客户端和服务端 |
| Firebase Installation ID（FID） | 消息发给哪个已在 FCM 注册的安装实例 | 客户端上报，服务端用于定向发送 |
| FCM Registration Token | 旧版接入用什么标识推送目标 | 仍使用 Token 注册的客户端和服务端 |
| APNs Device Token | Apple 如何定位接收推送的 App 和设备 | iOS、APNs 和 Firebase SDK |
| 服务端发送凭证 | 哪个服务有权向目标项目发消息 | 受信任的服务端 |

搜索 FCM 接入教程时，很容易同时看到 `getToken()` 和 `register()`。两套代码对应不同版本的注册流程。

- **新接入**按 [Firebase 的 FID 迁移指南](https://firebase.google.com/docs/cloud-messaging/migrate/tokens-to-fids) 启用 FID 注册。手动调用 `register()` 只会触发注册，等 Messaging 的注册回调返回 FID 后再上报。仅从 Firebase Installations 读到一个 ID，还不能确认消息注册成功。
- **维护旧应用**时，常见流程是 `getToken()` 取注册 Token，刷新后再次上报，服务端填 `Message.Token`。迁移期间要能区分客户端上报的两类值。Go Admin SDK [从 v4.21.0 起支持 `Message.Fid`](https://firebase.google.com/support/release-notes/admin/go)。

下文用 FID 单发。公开读书会向所有订阅者发同一份公告，也可以用 Topic。涉及个人阅读记录时，服务端还要按账号检查访问权限。

## 二、让手机先收到一条测试通知

先在 Firebase 控制台创建或选择项目，分别添加 Android 和 Apple 应用。核对 Android 的 application ID 和 iOS 的 Bundle ID，尤其留意测试包和正式包的差异。下面以两端使用同一个 Firebase 项目为例。

### Android

1. 将 `google-services.json` 放进应用模块，配置 Google Services 插件，引入 `firebase-messaging`。使用支持 FID 注册的版本，Android 最低为 25.1.0。
2. 在 `AndroidManifest.xml` 的 `<application>` 内启用 FID 注册，并按 [Android 接入指南](https://firebase.google.com/docs/cloud-messaging/android/get-started) 声明自己的 `FirebaseMessagingService`。
3. 在服务中重写 `onRegistered(installationId: String)`，保存并同步回调里的值。Android 13 及以上还要申请 `POST_NOTIFICATIONS` 运行时权限。

```xml
<meta-data
    android:name="firebase_messaging_installation_id_enabled"
    android:value="true" />
```

### iOS

1. 把 `GoogleService-Info.plist` 加入对应的应用 Target，引入 FirebaseMessaging（FID 注册最低为 12.16.0），初始化 Firebase，启用 Push Notifications 能力。
2. 在 Firebase 项目设置的 Cloud Messaging 页面上传对应的 APNs 认证密钥。FCM 发往 Apple 设备的消息仍然经过 APNs。
3. 在应用的 **Info.plist** 中将 `FirebaseMessagingInstallationIdEnabled` 设为布尔值 `YES`。设置 Messaging 代理，在 `messaging(_:didReceiveRegistration:)` 中取得有效 FID。
4. 申请通知权限并注册远程通知。如果禁用了 Firebase 的方法交换（swizzling），还需要手动把 APNs Device Token 交给 Messaging SDK。具体回调见 [Apple 平台接入指南](https://firebase.google.com/docs/cloud-messaging/ios/get-started)。

### 先用控制台单发

准备一台已授权的测试机，打开 App 等注册回调完成，再把 App 切到后台。在 Firebase 控制台的 Messaging 页面创建通知，填写标题和正文，选择 **Send test message**，填入测试机刚刚上报的 FID。

这一步绕过了业务服务。手机收到通知，就能先确认这个项目到这台设备的展示链路可用。后面换成自己的服务发送时，如果失败，就能优先排查服务端凭证、目标选择和消息内容。

## 三、把安装实例和账号关联起来

回到用户 42 的例子。假设他订阅了读书会，服务端保存了下面两条绑定记录。

| 用户 | 安装实例（示意） | 平台 | 最近上报的系统通知权限 |
| --- | --- | --- | --- |
| 42 | A | Android 手机 | 允许 |
| 42 | B | iPad | 关闭 |

这次只选择 A。若用户在 App 里取消了读书会订阅，两台设备都跳过。这样，**消息注册、系统展示权限、业务订阅**就能独立变化。

可以设计一个需要登录的接口，允许客户端重复上报同一个安装实例。下面是示意请求，路径和字段由业务自行定义。

```http
PUT /me/push-installations/current HTTP/1.1
Authorization: Bearer <登录凭证>
Content-Type: application/json

{
  "fid": "<Messaging 注册回调返回的 FID>",
  "platform": "android",
  "permissionGranted": true
}
```

服务端从已验证的登录态取得用户 ID。对单账号登录的 App，可以按项目和 FID 确定一条绑定，重复上报时更新账号、权限和最后同步时间。几个容易漏掉的时机如下。

- **注册早于登录**。先在本地保留注册结果，登录成功后再绑定。注册回调再次触发时，即使 FID 没变，也要允许重新同步。
- **切换账号**。用户 42 退出后，用户 99 在同一部手机上登录。解除旧绑定，再绑定新账号。若退出请求晚到，按旧账号和 FID 一起匹配，避免误删新绑定。
- **从系统设置回到 App**。重新读取权限并同步。服务端看到的是上次上报的状态，最终能否展示仍由设备决定。

更多关于注册信息刷新和清理的细节见 [FCM 注册管理建议](https://firebase.google.com/docs/cloud-messaging/manage-tokens)。

## 四、用 Go 发送书单提醒

在项目设置中确认已启用 Firebase Cloud Messaging API（HTTP v1），让运行服务的身份拥有目标项目的发送权限。下面使用 [Admin SDK 的应用默认凭证（ADC）](https://firebase.google.com/docs/admin/setup)。部署在支持运行时身份的环境时，优先给服务绑定合适的身份。本地如果使用服务账号 JSON，让 `GOOGLE_APPLICATION_CREDENTIALS` 指向仓库外的凭证文件，私钥只保留在服务端。

示例使用 Go 1.26 或更高版本，在空目录中执行以下命令。

```bash
go mod init example.com/fcm-note
go get firebase.google.com/go/v4@v4.23.0
```

将下面的代码保存为 `main.go`。这是一段单次运行的命令行程序。长期运行的服务可以在启动时初始化 Messaging 客户端，后续请求复用它。

```go
package main

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"flag"
	"fmt"
	"log"
	"os"
	"time"

	firebase "firebase.google.com/go/v4"
	"firebase.google.com/go/v4/messaging"
)

func main() {
	send := flag.Bool("send", false, "向测试设备实际发送一条通知")
	flag.Parse()
	project, fid := os.Getenv("FIREBASE_PROJECT_ID"), os.Getenv("TEST_FID")
	if project == "" || fid == "" {
		log.Fatal("请设置 FIREBASE_PROJECT_ID 和 TEST_FID")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	app, err := firebase.NewApp(ctx, &firebase.Config{ProjectID: project})
	if err != nil {
		log.Fatal("初始化 Firebase 失败，请检查项目配置")
	}
	client, err := app.Messaging(ctx)
	if err != nil {
		log.Fatal("初始化 Messaging 失败，请检查 ADC")
	}

	var id [16]byte
	rand.Read(id[:])
	msg := &messaging.Message{
		Fid: fid,
		Notification: &messaging.Notification{
			Title: "周末读书会",
			Body:  "本周的书单已更新，点击查看",
		},
		Data: map[string]string{
			"eventId": hex.EncodeToString(id[:]),
			"route":   "reading_list",
			"listId":  "42",
		},
	}

	if !*send {
		if _, err := client.SendDryRun(ctx, msg); err != nil {
			log.Fatalf("校验失败 (%T)，请检查凭证、权限和消息字段", err)
		}
		fmt.Println("校验通过，未投递")
		return
	}
	name, err := client.Send(ctx, msg)
	if messaging.IsUnregistered(err) {
		log.Fatal("目标已注销，请重新同步注册信息")
	}
	if err != nil {
		log.Fatalf("发送未确认 (%T)，请检查 FCM 错误码和网络", err)
	}
	fmt.Println("FCM 已受理", name)
}
```

把占位值替换成测试项目 ID 和自己的测试机 FID。项目 ID 可以在 Firebase 项目设置中找到，注意区分项目编号和项目 ID。

```bash
export FIREBASE_PROJECT_ID='your-test-project-id'
export TEST_FID='your-registered-test-fid'

# 只向 FCM 校验请求，手机不会收到通知
go run .

# 确认目标是自己的测试设备后，实际发送一条
go run . -send
```

[Admin SDK 的单发接口](https://firebase.google.com/docs/cloud-messaging/send/admin-sdk)成功时会返回类似 `projects/.../messages/...` 的消息 ID。这代表 **FCM 已受理**。手机是否展示、用户是否点击、书单是否成功打开，需要分开观察。

## 五、点击通知后怎样打开正确的页面

示例把一条消息拆成 [两个部分](https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type)。`notification` 放用户看到的标题和正文，`data` 放应用处理点击事件时需要的字段。Go SDK 用 `map[string]string` 表示数据，所以书单 ID 写成字符串 `"42"`。

用户点击时，客户端读取 `route=reading_list`，从预定义路由表中找到书单页，再用 `listId` 请求内容。若此时账号已经切换，服务端仍要按当前身份检查读取权限。锁屏上可能直接显示通知正文，敏感信息留到用户进入应用后再取。

我会用同一条书单消息检查三种状态。

| App 状态 | 重点检查 |
| --- | --- |
| 前台 | 回调是否收到数据，应用是否按预期展示横幅或更新页面 |
| 后台 | 系统是否只展示一条通知，点击后是否带上书单 ID |
| 冷启动 | 登录态和路由初始化之前能否留住点击参数，就绪后是否只跳转一次 |

[Android 的接收方式](https://firebase.google.com/docs/cloud-messaging/android/receive-messages)和 [iOS 的通知代理回调](https://firebase.google.com/docs/cloud-messaging/ios/receive-messages)不同。调试时先确认平台在当前状态下把消息交到了哪里。系统已经展示的通知，再由 App 创建一次本地通知，用户就可能看到两条。

## 六、收不到推送时，按最后一个成功的步骤排查

| 观察到的现象 | 下一步 |
| --- | --- |
| 没有注册回调 | 检查应用配置文件、SDK 版本、FID 开关、回调注册和自动初始化设置 |
| 控制台测试也收不到 | 核对项目、当前 FID、系统权限和网络。Android 再看通知渠道，iOS 再看 APNs 配置 |
| 控制台能发，服务端返回 403 | 检查服务身份和目标项目权限。若错误码为 `SENDER_ID_MISMATCH`，核对发送方和注册目标所属项目 |
| 返回 `INVALID_ARGUMENT` | 检查目标值、字段类型、保留键和载荷大小，避免把所有 400 都当成设备失效 |
| 返回 `UNREGISTERED` | 停用本次发送使用的旧目标，保留发送期间刚同步的新绑定 |
| 返回 429 或 503 | 降低发送速率，遵守 `Retry-After`，结合 SDK 的重试行为做退避 |
| 拿到消息 ID，点击却回到首页 | 查看点击回调里的 `data`，检查冷启动时登录恢复和路由初始化的顺序 |

超时还有一种容易忽略的情况。服务端提交请求后，FCM 可能已经受理，响应却没能传回来。此时重新提交有机会产生两条通知。示例里每次运行都生成一个新的 `eventId`，实际业务要在创建事件时生成并保存它，重试同一事件时沿用原值。客户端可以用它避免重复处理点击，但系统已经展示的两条通知，靠点击去重也无法撤回。

排查时保留业务事件 ID、FCM 消息 ID 和脱敏后的错误码，就能把一次发送与后续的点击、页面打开串起来。错误码和重试条件可以对照 [FCM 错误码表](https://firebase.google.com/docs/cloud-messaging/error-codes)，送达数据的含义见 [Firebase 消息送达说明](https://firebase.google.com/docs/cloud-messaging/understand-delivery)。
