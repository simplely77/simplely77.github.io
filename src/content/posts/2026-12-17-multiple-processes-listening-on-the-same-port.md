---
title: "多进程监听同一端口的方式"
slug: multiple-processes-listening-on-the-same-port
published: 2026-12-17
category: 学习笔记
tags: ["Linux","底层"]
description: "基于“一个端口能否被不同的进程监听”问题所展开的研究"
draft: false
---

在我之前普遍的认知中，一个端口只能被一个进程所监听，这是在收到过大量的 `address already in use` 报错信息后自动总结的规律。但是今天看到了一篇文章打破了我的固有认知，同一端口是可以被多个进程占用的，而且方式还有很多种。

先把条件限定得严格一点。假设几个进程在 Linux 的同一个网络命名空间里，都想监听 TCP 的 `127.0.0.1:8080`。

为什么要加这些条件？我一开始就想到了 K8s 的滚动更新。新旧两个 Pod 同时运行，都监听 8080，怎么就不冲突呢？看了下 [Pod 的网络模型](https://kubernetes.io/docs/concepts/workloads/pods/#pod-networking)，普通 Pod 各有自己的网络命名空间和 IP，端口自然也就各用各的。把两个容器放进同一个 Pod，它们就会共用一套 IP 和端口。

那在同一个网络命名空间里，第二个进程执行 `bind()` 的时候，怎么才能不报错？看完第一种方式才发现，第二个进程完全可以省掉这一步。

## 一、通过 fork 继承监听 Socket

这是传统的多进程服务器模型，比较经典的例子就是 Nginx。

为了看清楚文件描述符是怎么继承的，下面这段伪代码连续调用了两次 `fork()`。

```c
fd = socket(); // 申请一个套接字并返回文件描述符
bind(fd, 8080); // 将套接字绑定到 8080 端口
listen(fd); // 将套接字设置为监听状态

fork(); // 创建一个子进程
fork(); // 给上面的父子进程再创建各自对应的子进程
```

假设 `socket()` 返回了 `3`。`fork()` 时，子进程会得到父进程文件描述符表的一份副本。父子进程各自有一个编号为 `3` 的文件描述符（FD），它们指向内核里的同一个监听 Socket。

```text
用户空间

              父进程 ────①────▶ 进程 B
                │                 │
          ②     │                 │    ②
                ▼                 ▼
              进程 A            进程 C


   父进程      进程 A       进程 B       进程 C
    fd=3        fd=3        fd=3        fd=3
      │           │           │           │
──────┼───────────┼───────────┼───────────┼──────
内核空间
      │           │           │           │
      └───────────┴─────┬─────┴───────────┘
                        ▼
                  监听 Socket
                     :8080
                        │
                   全连接队列
                 [1][2][3][4]
```

- ① 第一次 `fork()`，父进程创建 B。
- ② 第二次 `fork()`，父进程创建 A，B 创建 C。

上半部分表示进程的创建关系，下半部分表示 Socket 的引用关系。

假设父进程只负责管理子进程，A、B、C 都执行 `conn = accept(fd);`。如果 A 先取到了连接 1，B 和 C 就取不到这条连接了。它们可以继续从同一个队列里取后面的连接。

这里的 `fd` 和 `conn` 很容易混。`fd` 对应监听 Socket，`accept()` 返回的 `conn` 对应一个新的、已经建立连接的 Socket。A 用 `conn` 和客户端收发数据，下次接收新连接时还可以继续用 `fd`。

这里有几个关键点。

- `socket()` 只调用了一次。
- `bind()` 只调用了一次。
- `listen()` 只调用了一次。
- 多个进程共享同一个监听 Socket。
- 多个进程共享同一个全连接队列。
- 父进程无须参与每次连接的分配。

所以，即使父进程这时候执行了 `close(3)`，三个子进程依然能接收新连接。父进程关掉的只是自己手里的那份引用。

参考 Linux 手册中的 [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html) 和 [accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html)。

## 二、通过进程间通信传递监听 Socket

假设 A 已经运行了一段时间，现在我又单独启动了一个进程 B，也想让它接收 8080 端口上的连接。B 启动时没有继承 A 的文件描述符，该怎么办？

既然 A 知道自己的监听 FD 是 3，直接把数字 3 发给 B 行不行？

不行。B 拿着 3 去查自己的文件描述符表，找到的可能是一个日志文件，也可能什么都找不到。

Linux 提供了一种跨进程传递文件描述符的方式。A 和 B 先通过 Unix Domain Socket 建立通信，再借助 [`SCM_RIGHTS`](https://man7.org/linux/man-pages/man7/unix.7.html) 把监听 FD 传过去。内核会在 B 的文件描述符表里分配一个可用的编号，让它指向 A 正在监听的那个 Socket。

```text
进程 A                              进程 B
  fd=3                               fd=7
    │                                  │
    └────────────────┬─────────────────┘
                     ▼
                监听 Socket
              127.0.0.1:8080
                     │
                 全连接队列
```

这里用到了两种 Socket。Unix Domain Socket 负责在本机的两个进程之间传递 FD，图里这个 TCP Socket 负责监听 8080 端口。传完以后，B 就可以直接调用 `accept(7)` 了。

这个过程用在服务热升级上就很有意思了。假设我正在下载一个大文件，下载到一半时服务要升级。

1. 旧进程 A 已经通过 `accept()` 拿到了我的连接，正在给我发文件。
2. 新进程 B 启动，接过监听 FD，开始接收新连接。
3. A 停止接收新连接，关闭自己手里的监听 FD，继续用之前的连接给我发文件。
4. 等手里的连接都处理完，A 再退出。

**我下载文件用的那条连接，从头到尾都在 A 手里。** 如果 A 传完监听 FD 就直接退出，下载仍然可能中断。

[OpenKruise 的 Sidecar 热升级示例](https://openkruise.io/zh/blog/sidecarset-hotupdate)就用到了这种方式。回头看前两种做法，区别在于 B 是启动时继承了监听 FD，还是启动后从 A 手里拿到了它。两种情况下都只需要执行一次 `bind()`。

## 三、通过 SO_REUSEPORT 复用端口

再回到最开始的问题。如果 A、B、C 各自执行一次 `socket()`、`bind()` 和 `listen()`，到底能不能成功？

可以。从 Linux 3.9 开始，可以给 Socket 设置 `SO_REUSEPORT`。三个进程各自执行下面这段伪代码。

```c
int fd = socket(AF_INET, SOCK_STREAM, 0);
int opt = 1;
setsockopt(fd, SOL_SOCKET, SO_REUSEPORT, &opt, sizeof(opt));
bind(fd, ...);  // 三个进程都绑定 127.0.0.1:8080
listen(fd, ...);
```

有两个地方要注意。**第一个进程也要在 `bind()` 之前设置这个选项**，并且绑定同一地址的进程要有相同的有效用户 ID（EUID）。如果 A 已经按默认方式监听了 8080，只给后来启动的 B 设置这个选项，B 还是会报 `address already in use`。

```text
   进程 A           进程 B           进程 C
     │                │                │
  accept()         accept()         accept()
     │                │                │
  Socket A         Socket B         Socket C
 队列 [1,4]        队列 [3]        队列 [2,5]
     ▲                ▲                ▲
     └────────────────┼────────────────┘
               内核选择监听 Socket
                      ▲
               127.0.0.1:8080
```

这次内核里有三个监听 Socket，每个都有自己的全连接队列。

拿图中的连接 2 举例。内核已经把它分给了 Socket C，即使这时候 A 正好空闲，A 对自己监听 FD 调用 `accept()` 也取不到连接 2。再看第一张图，A、B、C 都有机会从同一个队列里取到它。

还有一个名字很像的选项叫 `SO_REUSEADDR`。在上面的 Linux TCP 场景下，只设置这个选项，两个独立的 Socket 依然无法同时监听 `127.0.0.1:8080`。这两个选项的具体规则可以看 [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html)。

## 四、也可以让一个进程专门负责接收连接

既然第二种方式可以传递监听 FD，那能不能把 `accept()` 返回的 FD 也传给其他进程？

当然可以。假设有一个主进程和三个工作进程，主进程可以先接收连接，再决定把它交给谁处理。

```text
            监听 Socket :8080
                    │
              主进程 accept()
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
    连接 1        连接 2        连接 3
    进程 A        进程 B        进程 C
```

同样是传 FD，传一次监听 FD，工作进程以后就能自己接收新连接。传一次已连接 FD，工作进程只能拿到这一条连接。下一个客户端来了，还得由主进程再接收、再分发一次。

严格来说，这里只有主进程在监听 8080，多个进程共同处理这个端口上的连接。

## 五、怎么知道几个进程共享的是不是同一个 Socket？

在服务所在的网络命名空间里，可以先用 [ss](https://man7.org/linux/man-pages/man8/ss.8.html) 看看谁在监听 8080。

```bash
sudo ss -lntpe 'sport = :8080'
```

这里主要看三个值。输出里的 `pid` 是进程号，`fd` 是这个 Socket 在进程里的编号，`ino` 是它在内核中对应的 inode 号。拿到 PID 和 FD 后，还可以直接看 [`/proc/<pid>/fd/`](https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html) 下面的链接。

下面是用 Go 在 Alpine Linux 容器里做的三组实验。下面的 PID 和 FD 都是这次运行时的值，自己查的时候要换成 `ss` 输出里的值。

先让 A 通过 Unix Domain Socket 把监听 FD 传给 B，趁两个进程都持有这个 FD 时查看它们各自的链接。

```bash
readlink /proc/1/fd/4
# socket:[136645294]

readlink /proc/16/fd/5
# socket:[136645294]
```

这两个 FD 编号不同，指向的却是同一个 Socket。接着让 A 关闭自己的监听 FD，再向 8080 发起 20 次 TCP 连接，B 全部接收成功。

换成 `SO_REUSEPORT`，让两个进程各自创建监听 Socket，再看一次。

```bash
readlink /proc/1/fd/4
# socket:[136643286]

readlink /proc/21/fd/4
# socket:[136650310]
```

这回两个 FD 恰好都叫 4，指向的却是两个不同的 Socket。发起 20 次 TCP 连接，A 接到了 8 条，B 接到了 12 条。这个比例只是这一次的结果。

把启动子进程时继承 FD 的那组实验也放进来，一起比较。

| 方式 | 进程 A 的 FD | 进程 B 的 FD | 监听 Socket 数量 |
| --- | --- | --- | --- |
| 启动子进程时继承 FD | 4 | 3 | 1 |
| 通过 Unix Domain Socket 传递 FD | 4 | 5 | 1 |
| 各自设置 `SO_REUSEPORT` | 4 | 4 | 2 |

第一行里，为什么父进程的 FD 是 4，子进程拿到的却是 3？第一节的图展示的是刚执行完 `fork()` 的那一刻。实验里用 Go 的 [`exec.Cmd.ExtraFiles`](https://pkg.go.dev/os/exec#Cmd) 启动子进程，Go 会把传入的第一个额外文件安排在子进程的 3 号位置，所以编号变了。

只看某一时刻的 inode，可以判断两个进程是不是共用一个监听 Socket。至于它们是怎么拿到这个 Socket 的，还得看程序的启动和通信过程。

回到开头那个经常碰到的报错。以前我看到 `address already in use`，就觉得 8080 已经归某个进程了。现在再看，真正要问的是，**第二个进程还需要重新绑定 8080 吗？** 如果它已经拿到了原来的监听 FD，直接 `accept()` 就行。如果它要自己创建一个监听 Socket，再去看双方有没有在 `bind()` 前设置好 `SO_REUSEPORT`。
