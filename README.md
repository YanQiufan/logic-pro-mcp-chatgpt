# Logic Pro MCP · ChatGPT 桌面端本地安装记录

## 一分钟概览

这次在一台 Apple Silicon Mac 上，用 Homebrew 安装了上游 **LogicProMCP 3.20.2**，并注册了名为 **Logic Pro** 的 ChatGPT 桌面端本地插件。最终版插件为 **1.0.1**，通过 **STDIO** 启动，桌面端本地后端成功发现 **10 个 MCP 工具**。首次只读调用一度返回 `unobserved`，随后仓库所有者在自己的桌面端完成测试，确认全流程跑通。后续成功测试的具体授权变更和工具响应没有记录，因此下面的排障步骤保留了当时实际观察到的结果。

这套流程使用 ChatGPT 桌面应用自带的插件管理程序、现有 Homebrew 和上游服务器。全程没有另外安装 Codex CLI、部署远程服务器或使用公网隧道。首次测试只检查权限和读取工程，未导航界面、修改或保存工程。

## 可直接复制给 GPT 的安装提示词

在 **ChatGPT 桌面端**开启一个 **Work 本地**聊天，把下面整段发给 GPT。测试时在 Logic Pro 里打开一个你愿意用于只读验证的现有工程。

```text
请在我的 Mac 上安装并跑通 https://github.com/MongLong0214/logic-pro-mcp。
使用现有 Homebrew 安装上游 MCP Server，将它配置为 ChatGPT 桌面端的
本地 STDIO 插件，显示名为 Logic Pro，插件和服务器标识为 logic-pro。
不要另外安装 Codex CLI，不要部署远程服务器，不要使用公网隧道。
首次测试只读，不创建、保存、修改工程，不触发播放、录音、导出或 UI 导航。

1. 先检查 Homebrew 版本、前缀、Logic Pro 版本和目标 bundle ID。核对
   上游 Homebrew 配方和发布版本，安装后验证二进制绝对路径与 --version。
   如果会话沙箱阻止 Homebrew 在标准前缀中安装，把需要我在 macOS 终端
   执行的那一条命令发给我；我完成后你继续。
2. 写好插件清单和 mcp.json，将它注册到 ChatGPT 桌面端的个人本地插件
   目录。根据实际 Homebrew 前缀填路径。便携清单的 STDIO command
   用 env，把 LogicProMCP 的绝对路径放在 args 中。保留已有目录条目。
   可以使用桌面应用已自带的插件管理程序。
3. 验证插件已安装启用，并检查本地应用后端是否实际注册了 logic-pro。
   核对 MCP initialize 和 tools/list，确认能发现 logic_system 与
   logic_project。若后端能发现但聊天没有工具，请让我在新的桌面
   Work 本地聊天里选中 @Logic Pro 后重试。
4. 保持我要测的工程打开。先用该聊天调用 logic_system，参数为
   {"command":"permissions","params":{}}。检查实际 TCC 权限主体、
   辅助功能、到 Logic Pro 和 System Events 的自动化，以及 PostEvent。
   若主体只显示「另一应用」或未知，报告原样，先不要猜测或改系统权限。
5. 用 logic_project 调用
   {"command":"inspect_session","params":{"allow_ui_navigation":false}}；
   也可只读检查资源 logic://project/info。只有实际返回的工程名匹配
   打开的工程，且有实时取数证据，才报告读通。默认值、旧缓存、空工程名、
   unobserved 或只有工具列表时，都要说明还没通过实时读取验收。
6. 最后分开报告 Homebrew 安装、桌面插件加载、macOS 权限和实时只读
   验证的结果，以及还需要我手动做的事情。
```

## 1. Homebrew 安装

当时的环境为 Apple Silicon、macOS 27.3、Homebrew 7.0.19、Logic Pro 13.0。目标是桌面版 Logic Pro，bundle ID 为 `com.apple.logic10`。安装前核对了上游 README、Homebrew formula 和发布包校验值。[上游安装说明](https://github.com/MongLong0214/logic-pro-mcp#install) · [Homebrew formula](https://github.com/MongLong0214/logic-pro-mcp/blob/main/Formula/logic-pro-mcp.rb)

```sh
command -v brew
brew --version
brew --prefix
sw_vers

brew tap monglong0214/logic-pro-mcp https://github.com/MongLong0214/logic-pro-mcp
# 本次 Homebrew 7 用的是配方级信任。
brew trust --formula monglong0214/logic-pro-mcp/logic-pro-mcp
HOMEBREW_NO_AUTO_UPDATE=1 brew install monglong0214/logic-pro-mcp/logic-pro-mcp

brew list --versions logic-pro-mcp
"$(brew --prefix)/bin/LogicProMCP" --version
ls -l "$(brew --prefix)/bin/LogicProMCP"
```

会话第一次安装时，tap 和信任设置成功，下载的 **3.20.2** 发布包也通过了 SHA-256 校验，但 Homebrew 的 macOS 安装沙箱打开 `/dev/tty` 时返回 `EPERM`。随后重试时分配了终端，并把临时 Homebrew 缓存移到 `/private/tmp` 以避开文档目录。允许访问终端设备后，Homebrew 的子进程仍在嵌套沙箱中失败。进一步尝试 `HOMEBREW_AVOID_NESTED_SANDBOXING=1`，Homebrew 明确拒绝在默认前缀 `/opt/homebrew` 跳过自己的沙箱。

当前会话无法操作「终端」应用，最终由仓库所有者在 macOS「终端」执行上面那条 `brew install`。复查确认版本为 **3.20.2**，`/opt/homebrew/bin/LogicProMCP` 指向 Homebrew Cellar 中的二进制。

## 2. 配置和安装桌面插件

本次在 `~/.codex/plugins/logic-pro/` 放置了便携清单 `plugin.json`、MCP 配置 `mcp.json` 和兼容清单 `.codex-plugin/plugin.json`。便携清单在 `extensions.com.openai` 中声明 `requires_local_executor: true`，并将显示名设为 `Logic Pro`。兼容清单同步名称和版本，并包含 `"mcpServers": "./mcp.json"`。下面是最终版本的便携清单和 MCP 配置。[OpenAI 插件封装和个人本地目录说明](https://developers.openai.com/plugins/build/plugins)

`plugin.json`

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "logic-pro",
  "version": "1.0.1",
  "description": "Connect to the local Logic Pro MCP server over standard input and output.",
  "repository": "https://github.com/MongLong0214/logic-pro-mcp",
  "extensions": {
    "com.openai": {
      "requires_local_executor": true,
      "interface": {
        "displayName": "Logic Pro",
        "shortDescription": "Local Logic Pro tools",
        "longDescription": "Inspect the open Logic Pro project and control Logic Pro using the local Homebrew-installed MCP server.",
        "category": "Productivity",
        "defaultPrompt": "Read the currently open Logic Pro project. Use only read-only operations and summarize the project information available."
      }
    }
  }
}
```

`mcp.json`

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "logic-pro": {
      "type": "stdio",
      "command": "env",
      "args": [
        "/opt/homebrew/bin/LogicProMCP"
      ],
      "env": {
        "LOGIC_PRO_BUNDLE_ID": "com.apple.logic10",
        "LOGIC_PRO_MCP_SHARE_DIR": "/opt/homebrew/opt/logic-pro-mcp/share/logic-pro-mcp"
      }
    }
  }
}
```

其他 Homebrew 前缀上的用户应根据 `brew --prefix` 和 `brew --prefix logic-pro-mcp` 调整上述两个路径。维护个人目录时，应将下面的 `plugins` 条目合并到现有 `~/.agents/plugins/marketplace.json`，保留原有条目及顶层 `name`。这里的 `source.path` 相对于个人目录的根，即用户主目录。

```json
{
  "name": "personal-local",
  "interface": { "displayName": "Personal Local Plugins" },
  "plugins": [
    {
      "name": "logic-pro",
      "source": { "source": "local", "path": "./.codex/plugins/logic-pro" },
      "policy": { "installation": "INSTALLED_BY_DEFAULT", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

本次使用 ChatGPT.app **已自带**的二进制执行插件安装和查看。若使用已有个人目录，把 `@personal-local` 换成实际目录名。首次安装程序需要在 `~/.codex` 顶层创建原子写入用的临时文件，会话最初只被允许写配置文件和插件路径，因而报错。追加对该目录的写入授权后，安装程序更新了缓存与启用状态。

```sh
desktop_cli=/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex
"$desktop_cli" plugin add logic-pro@personal-local --json
"$desktop_cli" plugin list -m personal-local --json
```

## 3. 修复「插件已启用，但聊天没有工具」

最初的便携清单把 `/opt/homebrew/bin/LogicProMCP` 直接写在 `command`。直接启动二进制时，STDIO 握手和工具枚举都通过，但桌面应用后端 `plugin/read` 返回 `mcpServers: []`，`mcpServerStatus/list` 也为空。通过应用自带程序的 JSON-RPC `initialize → plugin/read → mcpServerStatus/list` 检查了这个差异，并用以下命令查看本机版本的协议定义：

```sh
desktop_cli=/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex
"$desktop_cli" app-server generate-json-schema --out ./app-server-schema
"$desktop_cli" app-server --stdio
```

排查时补过临时 `.mcp.json`，便携清单仍在时没有改善。临时移开便携清单后，兼容清单能加载服务器，这把问题缩小到便携配置的解析。OpenAI 的便携解析器要求 STDIO `command` 是裸可执行文件名或插件目录内部的 `./` 路径。[便携 STDIO 解析器源码](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/agent_plugin_config.rs)

最终保留了便携和兼容清单，把 `command` 改为 `env`，把 Homebrew 二进制绝对路径移到 `args`。移除临时 `.mcp.json`，将两份清单版本升到 **1.0.1** 后重新安装。复查时，本地后端列出了归属 `logic-pro@personal-local` 的 `logic-pro` 服务器和 **10 个工具**。已有聊天可能继续使用旧的工具列表。用新的桌面 **Work 本地**聊天选中 `@Logic Pro` 复测。[ChatGPT 插件使用说明](https://learn.chatgpt.com/docs/plugins)

## 4. 检查 macOS 权限与当前工程

打开 Logic Pro 中的现有工程，然后在桌面本地聊天里调用：

| MCP 工具或资源 | 参数 | 核对项 |
| --- | --- | --- |
| `logic_system` | `{"command":"permissions","params":{}}` | TCC 主体、辅助功能、两个自动化目标和 PostEvent |
| `logic_project` | `{"command":"inspect_session","params":{"allow_ui_navigation":false}}` | 工程名、工程状态、数据来源、是否发生 UI 导航 |
| `logic://project/info` | MCP `resources/read` | 工程名与数据来源。仅出现 `source: default` 时仍需验证实时读取 |

在「系统设置 → 隐私与安全性」里，首次检查看到 ChatGPT 的 **System Events** 自动化开关已开启，未找到对应的 Logic Pro 自动化条目，辅助功能列表中也未发现对应条目。本次没有代替用户更改权限。上游还提供以下只读诊断命令，注意它们反映的是**执行命令的启动上下文**，所以桌面权限以桌面聊天中的报告为准。[上游权限与 TCC 主体排障说明](https://github.com/MongLong0214/logic-pro-mcp/blob/main/docs/TROUBLESHOOTING.md#which-process-needs-the-permission)

```sh
"$(brew --prefix)/bin/LogicProMCP" --check-permissions
"$(brew --prefix)/bin/LogicProMCP" doctor
```

修复插件清单之后，桌面聊天里的首次只读调用返回了权限主体「另一应用」、空工程名和 `unobserved`。界面观察已确认当时有工程打开，但 MCP 音轨和通道条均未取得实时数据，也未执行 UI 导航。随后由仓库所有者继续测试，并确认全流程跑通。复用时应以自己那次实际返回的工程名和实时证据为验收依据。

## 上游

本仓库记录安装和排障过程。MCP 服务实现、发布包及支持问题见 [MongLong0214/logic-pro-mcp](https://github.com/MongLong0214/logic-pro-mcp)。
