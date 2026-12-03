# Wave Terminal：架构、终端数据流与开发环境

Wave 是一个本地多进程桌面应用。看代码时可以从三个问题入手：谁画界面（React），谁操作系统资源并保存数据（Go），谁把它们装进桌面窗口（Electron）。

## 三层分别负责什么

| 层 | 主要职责 | 源码入口 |
| --- | --- | --- |
| React 渲染进程 | 用 TypeScript 和 React 19 实现工作区、标签页和分屏；用 Jotai 管理界面状态，Tailwind CSS 和样式表控制外观。终端用 xterm.js 显示字符和采集输入，文件编辑器用 Monaco。 | [视图组件](../frontend/app/view/)、[前端状态与通信](../frontend/app/store/) |
| Electron 主进程 | 创建原生窗口、管理菜单和应用更新；启动本机 Go 服务 `wavesrv`。渲染进程通过 preload 暴露的 API 调用这些桌面能力。 | [启动 Go 服务](../emain/emain-wavesrv.ts)、[preload 桥接](../emain/preload.ts) |
| Go 服务与远端助手 | 维护工作区、标签页和块的关系，将应用对象保存到 SQLite；管理 Shell、SSH、WSL 和后台任务；提供文件读写、系统指标、进程查询、配置监听，以及 AI 模型与工具调用。 | [服务入口](../cmd/server/main-server.go)、[工作区对象](../pkg/wcore/workspace.go)、[对象存储](../pkg/wstore/)、[远端操作](../pkg/wshrpc/wshremote/)、[AI 会话](../pkg/aiusechat/usechat.go) |

例如，编辑远程文件时，未保存的文本和选区由前端编辑器维护；点击保存后，前端请求 Go 的 `FileWriteCommand`，由后端将内容写到目标位置。这个请求不需要 Electron 主进程中转。

## 前后端怎么通信

终端这条链路用的是 **wshrpc + WebSocket**：wshrpc 定义“调用哪个命令、参数是什么”，WebSocket 负责在渲染进程和本机 `wavesrv` 之间传输消息。RPC 接口以 [Go 定义](../pkg/wshrpc/wshrpctypes.go)为源，生成[前端 TypeScript 客户端](../frontend/app/store/wshclientapi.ts)。[前端路由](../frontend/app/store/wshrpcutil.ts)通过 WebSocket 收发消息；后端通过 WPS（Wave 的发布订阅机制）把终端输出等变化推送给订阅者。

并非所有通信都走这条链路：部分[数据服务](../frontend/app/store/wos.ts)通过本地 HTTP 的 `/wave/service` 调用；原生窗口和菜单等桌面操作使用 Electron IPC；Go 服务也监听本地域套接字，供其他本地客户端接入。

## 本地终端：从按键到屏幕

1. **启动一次 Shell。** xterm.js 得到行列数后，前端用 `ControllerResyncCommand` 把块 ID 和尺寸发给后端。需要启动会话时，Go 选取配置的 Shell（未指定则检测本机 Shell），设置工作目录和环境变量，用 `exec.Command` 构造命令，再用 `pty.StartWithSize` 启动进程并连接伪终端（PTY）。见 [`StartLocalShellProc`](../pkg/shellexec/shellexec.go)。
2. **输入是字节，不是执行命令的 RPC。** 用户键入 `ls` 并回车时，前端用 `ControllerInputCommand` 发送块 ID 和输入字节。Go 的[块控制器](../pkg/blockcontroller/shellcontroller.go)把字节写入已有 PTY；解析并执行 `ls` 的是 Shell。调整窗口大小则更新 PTY 行列数，不用重启 Shell。
3. **输出不等命令结束。** Go 在单独的 goroutine 中连续读取 PTY，每次最多 4096 字节，不等待换行。[`HandleAppendBlockFile`](../pkg/blockcontroller/blockcontroller.go)先把字节追加到该块的 `term` 文件，再发布 `blockfile` 事件。事件带有块标识和 Base64 编码的新增字节，前端无需为每次通知重新读文件。
4. **显示与恢复是两条路径。** [终端视图](../frontend/app/view/term/termwrap.ts)实时接收 `append` 事件，解码后交给 `terminal.write()`；颜色和光标移动由 xterm.js 解释。重新打开视图时则先读取已有快照（如果有），再从记录的偏移量读取后续输出。恢复画面不等于重新执行命令。

## SSH 终端：哪一段不同

普通 SSH 终端复用上述前端和块控制器。区别在于：**PTY 与 Shell 在远端，前端只连接本机 Go 服务，不直接连接 SSH。**

- **启动：** Go 在已有 SSH 连接上开一个 session，按前端行列数调用 `RequestPty("xterm-256color", ...)`。不使用 Wave 远端助手 `wsh` 时，调用 `session.Shell()` 启动远端默认 Shell；启用 `wsh` 时，Go 获取远端环境信息，构造带 Wave 集成参数的 Shell 启动命令。两条路径见 [`StartRemoteShellProcNoWsh` 和 `StartRemoteShellProc`](../pkg/shellexec/shellexec.go)。
- **输入和输出：** 本机 Go 将输入管道接到 SSH session 的 stdin，将 stdout 和 stderr 接到同一条输出管道。按键经 SSH 到远端 PTY；返回的字节进入和本地终端相同的 `term` 文件与 WPS 推送流程。窗口大小变化通过 [`WindowChange`](../pkg/shellexec/conninterface.go) 通知远端。
- **持久会话是另一条路径：** 使用 `term:durable` 的 SSH 终端由[持久 Shell 控制器](../pkg/blockcontroller/durableshellcontroller.go)管理远端 job，可在断线后重新连接。不要把普通 SSH session 的管道读写当作持久会话的实现，也不要把可恢复的终端画面当作远端进程仍存活的证明。

## 从源码运行

以下以 **Windows x64** 为例。若只想使用桌面应用，直接安装[官方发行版](https://www.waveterm.dev/download)，无需配置开发工具链。

| 工具 | 版本与用途 |
| --- | --- |
| Git | 获取源码及 Git 依赖。 |
| Node.js 和 npm | 使用 Node.js 22 LTS 的最新补丁版；[package.json](../package.json) 声明包管理器为 `npm@10.9.2`。Electron、Vite 和前端依赖由 npm 安装。 |
| Go | 当前 [go.mod](../go.mod) 要求 Go 1.26.8 或更高版本，用于编译 `wavesrv` 和 `wsh`。 |
| Go Task | 安装 [Task v3](https://taskfile.dev/installation/)，命令名是 `task`；它按 [Taskfile.yml](../Taskfile.yml) 编排构建。 |
| Zig | Windows 构建使用 `zig cc` 编译 CGO 依赖；确保 `zig` 在 `PATH` 中。Linux 还需 `zip` 和 Zig；其他平台细节见 [BUILD.md](../BUILD.md)。 |

安装工具并重新打开 PowerShell，在仓库根目录执行：

```powershell
task init
task dev
```

`task init` 用于首次安装 npm 依赖、同步 Go 模块；首次下载需要网络。`task dev` 会生成接口代码、构建 Go 后端和 `wsh`，再启动支持前端热更新的 Electron 应用。不要用裸 `npm run dev` 代替首次完整启动：它只启动 Electron/Vite，不会先构建 Go 二进制。

仅运行本地终端不需要 Docker、外部数据库、SSH 服务器、WSL 或 AI API Key。要验证 SSH 链路，再准备一台可登录的 SSH 主机及对应凭据即可。
