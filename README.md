# ZCMCL

ZCMCL 的根仓库，介绍并说明各组件各自的仓库地址。

ZCMCL（ZeroCore Minecraft Launcher，零核我的世界启动器）是一个 Minecraft 启动器项目，**内核完全自研**，界面观感与交互手感参照 PCL2-CE 独立实现，业务逻辑与数据全部由内核提供；不内嵌、不调用 PCL / HMCL / BMCL 的成品逻辑，也不逆向或复制其代码与资源。

## 架构

内核与界面彻底分离，两者以命名管道 + JSON-Line 通信：

```
C# WPF 界面（独立进程）                 Go 内核（独立常驻进程）
ZCMCL.UI + ZCMCL.UILIB  ──IPC──►  app 用例 ──► core（版本 / 资源 / 参数 / 启动 / 账户）
                                               └─► infra（HTTP / 镜像 / 下载 / 加密 / 进程）
```

这样带来的是崩溃隔离、**关闭界面后下载继续**、界面可随时重连、内核可被 CLI 与集成测试直接驱动，将来换一套界面也不用重写内核。

## 组件与仓库

| 组件 | 职责 | 仓库地址 |
|---|---|---|
| **ZCMCL.CORE** | 内核（Go）：实例与版本管理、启动链、账户（离线 / 外置 Yggdrasil）、下载引擎，以及 IPC 协议定义与 CLI | https://github.com/DLZstudio/ZCMCL.CORE |
| **ZCMCL.UI** | 界面（C# / .NET + WPF，XAML + MVVM）：页面、交互与 IPC 客户端，只负责渲染与交互 | https://github.com/DLZstudio/ZCMCL.UI |
| **ZCMCL.UILIB** | 界面基础库（WPF）：动画引擎、主题/配色、SVG 图标与一套控件样式，供 ZCMCL.UI 复用 | https://github.com/DLZstudio/ZCMCL.UILIB |

### ZCMCL.CORE

https://github.com/DLZstudio/ZCMCL.CORE

Go 内核，可独立运行、常驻后台。负责实例与版本、资源与下载、启动参数拼装、账户与登录、任务与诊断；同时定义 UI↔内核的 IPC 方法、事件与错误码，并提供命令行入口。

### ZCMCL.UI

https://github.com/DLZstudio/ZCMCL.UI

启动器界面层，技术栈为 C# + WPF。构建时通过 `ProjectReference` 引用同级的 `ZCMCL.UILIB` 工程，运行时通过命名管道连接内核。

### ZCMCL.UILIB

https://github.com/DLZstudio/ZCMCL.UILIB

从 PCL2-CE 的 `PCL.Core` 抽取、精简并重命名的 WPF UI 基础库，只保留界面需要的那部分（动画引擎、主题与配色、SvgIcon、控件样式、配置、日志、HTTP/DNS），业务逻辑一律移除。

## 获取代码

三个仓库互为同级目录（`ZCMCL.UI` 会按相对路径 `..\ZCMCL.UILIB` 查找依赖）：

```powershell
git clone https://github.com/DLZstudio/ZCMCL.CORE
git clone https://github.com/DLZstudio/ZCMCL.UI
git clone https://github.com/DLZstudio/ZCMCL.UILIB
```

各自仓库内的 README 说明了构建、运行与发布方式；产物放到同一目录即可运行（界面会自动拉起内核）。

## 许可

各组件的许可状态以其仓库内的 `LICENSE`、`NOTICE` 与第三方声明为准。需要注意：`ZCMCL.UILIB` 是混合许可库，含 PCL2 衍生代码，分发时必须随包附带相应声明文件。
