# 一段提示词，把 Logic Pro 接入 ChatGPT

**简体中文** · [English](./README.en.md)

在 Mac 上把 **Logic Pro** 接入 ChatGPT 桌面端。在本地聊天里选中 `@Logic Pro`，就可以让 GPT 读取当前工程。下方的提示词涵盖 Homebrew 安装、STDIO 插件注册和首次只读测试。

这套流程已在 Apple Silicon Mac、macOS 27.3、Logic Pro 13.0、LogicProMCP 3.20.2 上跑通。仓库提供 **1.0.1 版插件配置包**。整个流程使用 ChatGPT 桌面端和 Homebrew，无需另装 Codex CLI、部署服务器或开公网隧道。首次测试只读。

## 直接复制给 GPT

在 Mac 上打开 **ChatGPT 桌面端 → Work → 在本地工作**。复制下方提示词。可先下载并附上 [插件配置包](./logic-pro-chatgpt.zip)，也可以让 GPT 从提示词中的仓库链接获取。测试时，在 Logic Pro 中打开一个你愿意用于验证的已有工程。

```text
请在这台 Mac 上安装并跑通 Logic Pro MCP，让我能在 ChatGPT 桌面端的
本地聊天里选择 @Logic Pro，读取 Logic Pro 当前打开的工程。

教程仓库：
https://github.com/YanQiufan/logic-pro-mcp-chatgpt
插件配置包（ZIP 下载）：
https://github.com/YanQiufan/logic-pro-mcp-chatgpt/raw/refs/heads/main/logic-pro-chatgpt.zip
上游服务器：
https://github.com/MongLong0214/logic-pro-mcp

优先复用仓库根目录的 logic-pro-chatgpt.zip 或我已附上的同名文件。
先解压检查 plugin.json、mcp.json 和兼容清单，再按实际 Homebrew
前缀调整路径。用 Homebrew 安装上游 LogicProMCP，确认可执行文件路径
和版本。无需另装 Codex CLI、部署服务器或使用公网隧道。

把 Logic Pro 登记到 ChatGPT 桌面端个人插件目录，保留原有条目。
安装并启用它，验证 MCP 握手和工具发现。如果当前聊天没有新工具，
请让我在新的桌面 Work 本地聊天选中 @Logic Pro 后继续。

首次测试只读。先调用 logic_system 的 permissions，记录实际权限主体、
辅助功能、Logic Pro 和 System Events 的自动化，以及 PostEvent。
如果主体不明确，请原样报告，先别猜测该授权给哪个进程。需要 macOS
确认或需要我在原生终端执行命令时，只交给我必要的那一步，完成后继续。

保持当前工程打开，调用 logic_project 的 inspect_session，并将
allow_ui_navigation 设为 false。可再读取 logic://project/info。
不要改动或保存工程，不要播放、录音、导出或导航界面。报告它是否
读到了正确的工程名，以及数据是否来自实时读取。把 Homebrew 安装、
插件加载、权限和工程读取分别列出。默认值、旧缓存或 unobserved
都不能算实时读取通过。
```

## 插件包里有什么

[下载 logic-pro-chatgpt.zip](./logic-pro-chatgpt.zip)。安装时使用解压出来的 `logic-pro/`，保留隐藏的 `.codex-plugin/` 子目录。

| 文件 | 用途 |
| --- | --- |
| `plugin.json` | 定义插件名称、版本和显示名，并声明需要本地执行 |
| `mcp.json` | 定义怎样启动 LogicProMCP，以及使用哪种传输方式 |
| `.codex-plugin/plugin.json` | 为识别旧格式的桌面端提供兼容清单 |

包内是配置文件。服务器程序由 Homebrew 安装。**换到一台 Mac 时，可以复用同一个包和提示词**，在新 Mac 安装服务器、注册插件并检查本机权限。默认启动路径使用 Apple Silicon 常见的 `/opt/homebrew` 前缀，其他安装位置以 `brew --prefix` 的结果为准。 [OpenAI 本地插件封装说明](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)

配置包 SHA-256

```text
fef05ddbba29fbd64ece38b2c410d539537d88c775bfa6efc0f9e4692de7f7fa
```

## 1. 安装 LogicProMCP

按上游配方安装并确认版本。以下配方级信任命令适用于本次使用的 Homebrew 7。其他版本以本机 `brew trust --help` 和上游文档为准。 [上游 Homebrew 安装说明](https://github.com/MongLong0214/logic-pro-mcp#install)

```sh
brew --version
brew --prefix
brew tap monglong0214/logic-pro-mcp https://github.com/MongLong0214/logic-pro-mcp
brew trust --formula monglong0214/logic-pro-mcp/logic-pro-mcp
HOMEBREW_NO_AUTO_UPDATE=1 brew install monglong0214/logic-pro-mcp/logic-pro-mcp

brew list --versions logic-pro-mcp
"$(brew --prefix)/bin/LogicProMCP" --version
```

**遇到 `/dev/tty` 的 `EPERM` 或嵌套沙箱报错时**，请在 macOS 原生「终端」执行上面那条 `brew install`，完成后回到 ChatGPT 继续。复现时，tap、配方信任、下载和 SHA-256 校验均已成功，失败发生在安装阶段。为重试分配终端、将缓存移到 `/private/tmp` 并授权终端设备后，Homebrew 子进程仍受嵌套沙箱限制。在默认前缀 `/opt/homebrew` 下，Homebrew 也拒绝了 `HOMEBREW_AVOID_NESTED_SANDBOXING=1`。原生终端安装完成后，版本检查返回 **3.20.2**。这个问题和 Logic Pro 后续的辅助功能、自动化权限是两项独立检查。

## 2. 注册 ChatGPT 桌面插件

解压后将 `logic-pro/` 放到 `~/.codex/plugins/`，然后在 `~/.agents/plugins/marketplace.json` 的 `plugins` 数组中添加下面的条目。已有个人目录时保留顶层 `name` 和其他插件条目。没有个人目录时，可以使用 `personal-local` 作为目录名。 [个人本地目录格式](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)

```json
{
  "name": "logic-pro",
  "source": { "source": "local", "path": "./.codex/plugins/logic-pro" },
  "policy": { "installation": "INSTALLED_BY_DEFAULT", "authentication": "ON_INSTALL" },
  "category": "Productivity"
}
```

在桌面插件目录安装或刷新 **Logic Pro**。在本次验证的桌面版本中，也可以调用 **ChatGPT.app 已经自带**的插件管理程序。使用其他个人目录名时，更换命令中的 `personal-local`。

```sh
desktop_cli=/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex
"$desktop_cli" plugin add logic-pro@personal-local --json
"$desktop_cli" plugin list -m personal-local --json
```

如果安装器在 `~/.codex/.tmp…` 报写入失败，检查当前会话是否能在 `~/.codex` 顶层创建临时文件，或改用桌面端的插件目录。插件安装后，在新的 **Work 本地**聊天选择 `@Logic Pro`。

### STDIO 怎么工作

ChatGPT 桌面端读取 `mcp.json`，启动 LogicProMCP，给子进程接上两条管道。请求通过服务器的标准输入 `stdin` 送到这个进程，回复通过标准输出 `stdout` 返回。管道负责把请求送到对应进程，消息的工具名决定服务器要执行什么，JSON-RPC 的 `id` 用来匹配请求和回复。

### 插件显示了，但工具没有出现

最初把 `/opt/homebrew/bin/LogicProMCP` 直接写入便携配置的 `command` 时，服务器可以单独启动，但桌面端的 `plugin/read` 返回空的 `mcpServers`，`mcpServerStatus/list` 也没有服务器。单独加载兼容清单时又能发现工具，这把问题定位到了便携配置的解析。OpenAI 的便携解析器要求 `command` 是裸可执行文件名，或插件内的 `./` 路径。最终配置使用 `"command": "env"` 和 `"args": ["/opt/homebrew/bin/LogicProMCP"]`。重新安装 **1.0.1** 后，本地后端识别了 **10 个工具**。 [便携 STDIO 解析器源码](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/agent_plugin_config.rs)

## 3. 只读验收和权限排查

保持 Logic Pro 的工程窗口打开，在选中了 `@Logic Pro` 的桌面本地聊天中执行。

| 检查 | 请求 | 过关标准 |
| --- | --- | --- |
| 工具发现 | MCP `initialize`、`tools/list` | 能发现 `logic_system` 和 `logic_project` |
| macOS 权限 | `logic_system`，参数 `{"command":"permissions","params":{}}` | 能判断实际启动上下文的权限状态 |
| 当前工程 | `logic_project`，参数 `{"command":"inspect_session","params":{"allow_ui_navigation":false}}` | 返回的工程名匹配已打开工程，有实时读取证据 |
| 工程资源 | 可选的 `resources/read`，URI 为 `logic://project/info` | 能核对工程名和数据来源，`source: default` 代表默认值 |

权限属于 macOS 实际评估的进程，也就是报告中的 **TCC 主体**。在同一个桌面聊天中检查辅助功能、到 Logic Pro 与 System Events 的自动化，以及 PostEvent。如果只报告「另一应用」，先确认进程身份再考虑授权。`LogicProMCP --check-permissions` 和 `LogicProMCP doctor` 也可用于只读诊断，终端中的结果只反映其启动上下文。 [上游权限排障说明](https://github.com/MongLong0214/logic-pro-mcp/blob/main/docs/TROUBLESHOOTING.md#which-process-needs-the-permission)

验证过程中，首次桌面调用返回空工程名和 `unobserved`，音轨和通道条均未取得实时数据，且未执行 UI 导航。后续本机测试确认全流程跑通，具体授权变更和工具响应没有记录。复用时，以实际返回的工程名和实时数据为准。

## 4. 换 Mac 或从手机使用

- **换 Mac 本地用。** 下载同一份配置包，用开头的提示词在新 Mac 重做 Homebrew 安装、插件登记和本机权限检查。同一 ChatGPT 账号可以继续使用聊天，服务器程序和系统授权需要在执行它的 Mac 上配置。 [ChatGPT 本地插件说明](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **从另一设备访问原 Mac。** 如果账号和设备支持 ChatGPT 的远程连接，在原 Mac 的桌面端打开「设置 → 连接 → 控制这台 Mac」并配对。由原 Mac 继续运行 LogicProMCP，读取原 Mac 上打开的工程。原 Mac 需要在线、唤醒并运行桌面应用。普通网页或手机聊天无法直接在设备上启动这个 STDIO 插件。 [ChatGPT 远程连接说明](https://learn.chatgpt.com/docs/remote-connections)

## 上游项目

服务器源码、Homebrew 配方和发布包由 [MongLong0214/logic-pro-mcp](https://github.com/MongLong0214/logic-pro-mcp) 提供。本仓库提供 ChatGPT 桌面端安装教程和配套插件配置。
