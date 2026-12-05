# Connect Logic Pro to ChatGPT with One Prompt

[简体中文](./README.md) · **English**

Set up Logic Pro MCP on your Mac, add `@Logic Pro` to ChatGPT Desktop, and verify that it can read the open project. The prompt below covers Homebrew installation, local STDIO plugin setup, and a first read-only test.

This workflow was verified on an Apple Silicon Mac running macOS 27.3, Logic Pro 13.0, and LogicProMCP 3.20.2. The repository includes version **1.0.1** of the plugin configuration. You can use ChatGPT Desktop and Homebrew without installing a separate Codex CLI, deploying a server, or opening a public tunnel.

## Copy this prompt into ChatGPT

On your Mac, open **ChatGPT Desktop → Work → Work locally** and paste the prompt below. You can attach the [plugin ZIP](./logic-pro-chatgpt.zip) or let ChatGPT fetch it from the repository. Open an existing Logic Pro project you are comfortable using for the read-only test.

```text
Install and verify Logic Pro MCP on this Mac so I can select @Logic Pro in a
local ChatGPT Desktop chat and read the project currently open in Logic Pro.

Setup guide:
https://github.com/YanQiufan/logic-pro-mcp-chatgpt
Plugin configuration ZIP:
https://github.com/YanQiufan/logic-pro-mcp-chatgpt/raw/refs/heads/main/logic-pro-chatgpt.zip
Upstream MCP server:
https://github.com/MongLong0214/logic-pro-mcp

Use logic-pro-chatgpt.zip from the repository root or the copy I attached.
Extract it and inspect plugin.json, mcp.json, and the compatibility manifest.
Install the upstream LogicProMCP with Homebrew, confirm the executable path and
version, and adjust the plugin paths to match this Mac's Homebrew prefix.
Do not install a separate Codex CLI, deploy a server, or open a public tunnel.

Register Logic Pro in ChatGPT Desktop's personal local plugin marketplace.
Preserve existing marketplace entries. Install and enable the plugin, then
verify the MCP handshake and tool discovery. If this chat does not have the
new tools, ask me to select @Logic Pro in a fresh local Work chat.

Keep the first test read-only. Call logic_system with the permissions command.
Report the actual macOS TCC principal, Accessibility, Automation for Logic Pro
and System Events, and PostEvent. If the principal is unclear, report the
label as returned before suggesting a permission change. If macOS needs my
confirmation or Homebrew must run in the native Terminal, hand me that step
and continue after I complete it.

With the current project open, call logic_project with inspect_session and
allow_ui_navigation set to false. You may also read logic://project/info.
Do not modify or save the project, start playback or recording, export, or
navigate the UI. Report whether the returned project name matches and whether
the data came from a live read. Report Homebrew installation, plugin loading,
permissions, and project readback separately. Default values, stale cache,
and an unobserved project do not count as a successful live read.
```

## What's in the plugin ZIP

[Download logic-pro-chatgpt.zip](./logic-pro-chatgpt.zip). Use the extracted `logic-pro/` folder and keep its hidden `.codex-plugin/` subdirectory.

| File | Purpose |
| --- | --- |
| `plugin.json` | Sets the plugin name, version, and display name, and declares that the plugin runs locally |
| `mcp.json` | Specifies how to launch LogicProMCP and which transport to use |
| `.codex-plugin/plugin.json` | Provides a compatibility manifest for desktop clients that recognize the older format |

Homebrew installs the server executable. You can reuse the same ZIP and prompt on another Mac after setting up the server, plugin, and permissions on that Mac. The default executable path uses `/opt/homebrew`, the common Apple Silicon prefix. Use the actual prefix reported by `brew --prefix` when it differs. [OpenAI's local plugin packaging guide](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)

Plugin ZIP SHA-256

```text
fef05ddbba29fbd64ece38b2c410d539537d88c775bfa6efc0f9e4692de7f7fa
```

## 1. Install LogicProMCP

Install from the upstream formula and check the resulting version. The formula-level trust command below is the one used with Homebrew 7. For other versions, check `brew trust --help` and the upstream instructions. [Upstream Homebrew instructions](https://github.com/MongLong0214/logic-pro-mcp#install)

```sh
brew --version
brew --prefix
brew tap monglong0214/logic-pro-mcp https://github.com/MongLong0214/logic-pro-mcp
brew trust --formula monglong0214/logic-pro-mcp/logic-pro-mcp
HOMEBREW_NO_AUTO_UPDATE=1 brew install monglong0214/logic-pro-mcp/logic-pro-mcp

brew list --versions logic-pro-mcp
"$(brew --prefix)/bin/LogicProMCP" --version
```

**If Homebrew reports `EPERM` on `/dev/tty` or a nested sandbox error**, run the `brew install` line in macOS Terminal, then return to ChatGPT. In the verified setup, tapping the repository, trusting the formula, downloading the release, and checking its SHA-256 all succeeded. The failure occurred during installation. Allocating a terminal, moving the cache to `/private/tmp`, and granting access to the terminal device still left Homebrew's child process blocked by the nested sandbox. Homebrew also rejected `HOMEBREW_AVOID_NESTED_SANDBOXING=1` under its default `/opt/homebrew` prefix. After installation in native Terminal, the version check returned **3.20.2**. Logic Pro's Accessibility and Automation permissions are checked separately.

## 2. Register the ChatGPT Desktop plugin

Place the extracted `logic-pro/` folder in `~/.codex/plugins/` and add this entry to the `plugins` array in `~/.agents/plugins/marketplace.json`. Keep the existing top-level `name` and other entries. If you need a new personal marketplace, `personal-local` works as its name. [Personal marketplace format](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)

```json
{
  "name": "logic-pro",
  "source": { "source": "local", "path": "./.codex/plugins/logic-pro" },
  "policy": { "installation": "INSTALLED_BY_DEFAULT", "authentication": "ON_INSTALL" },
  "category": "Productivity"
}
```

Install or refresh **Logic Pro** in the desktop plugin directory. The tested version of ChatGPT.app also includes the plugin manager used by the commands below. Replace `personal-local` with the actual name of your marketplace if it differs.

```sh
desktop_cli=/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex
"$desktop_cli" plugin add logic-pro@personal-local --json
"$desktop_cli" plugin list -m personal-local --json
```

If the installer cannot write a temporary file at `~/.codex/.tmp…`, check whether the current session can create files at the top level of `~/.codex`, or use the desktop plugin directory. After installation, select `@Logic Pro` in a fresh local Work chat.

### How STDIO works

ChatGPT Desktop reads `mcp.json`, launches LogicProMCP, and connects two pipes to the child process. Requests reach the server through standard input (`stdin`). Replies come back through standard output (`stdout`). The pipe determines which process gets the request. The tool name tells the server what to run, and the JSON-RPC `id` matches each reply to its request.

### The plugin appears but no tools are available

When the portable manifest initially used `/opt/homebrew/bin/LogicProMCP` directly as `command`, the binary could launch independently, but the desktop backend returned an empty `mcpServers` list from `plugin/read` and no server from `mcpServerStatus/list`. Loading the compatibility manifest alone exposed the tools, which isolated the issue to the portable configuration. OpenAI's portable parser accepts an executable name by itself or a contained `./` path for `command`. The shipped config uses `"command": "env"` and `"args": ["/opt/homebrew/bin/LogicProMCP"]`. After reinstalling version **1.0.1**, the local backend discovered **10 tools**. [Portable STDIO parser source](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/agent_plugin_config.rs)

## 3. Verify project readback and macOS permissions

Keep the Logic Pro project window open and run these checks in a local desktop chat with `@Logic Pro` selected.

| Check | Request | What to verify |
| --- | --- | --- |
| Tool discovery | MCP `initialize` and `tools/list` | Both `logic_system` and `logic_project` are available |
| macOS permissions | `logic_system` with `{"command":"permissions","params":{}}` | The report describes the permissions of the actual launch context |
| Current project | `logic_project` with `{"command":"inspect_session","params":{"allow_ui_navigation":false}}` | The project name matches the open project and the result shows evidence of a live read |
| Project resource | Optional `resources/read` for `logic://project/info` | Check the project name and source. `source: default` means the values are defaults |

The process macOS evaluates is the **TCC principal**. Check Accessibility, Automation for Logic Pro and System Events, and PostEvent from the same chat that launches the server. If the report says only “another application,” identify the actual principal before changing permissions. `LogicProMCP --check-permissions` and `LogicProMCP doctor` are also read-only checks. Running them in Terminal reports the Terminal launch context. [Upstream macOS permissions guide](https://github.com/MongLong0214/logic-pro-mcp/blob/main/docs/TROUBLESHOOTING.md#which-process-needs-the-permission)

In the first desktop test, the project name was empty, the status was `unobserved`, and live track and channel strip data were unavailable. The test did not navigate the UI. A later test on the same Mac confirmed the workflow end to end. The exact permission changes and tool responses from that later test were not recorded. Use the project name and live data from your own test as the acceptance criteria.

## 4. Use the plugin on another Mac or from a phone

- **Move to another Mac.** Download the same ZIP and use the prompt at the top of this guide to install the server, register the plugin, and check permissions on the new Mac. The server and macOS permissions are configured on the Mac that runs the plugin. [ChatGPT local plugin guidance](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **Access the original Mac from another device.** If your account and devices support ChatGPT remote connections, pair them from **Settings → Connections → Control this Mac** on the host. LogicProMCP runs on that Mac and reads the project open there. Keep the host awake, online, and running ChatGPT Desktop. A regular web or mobile chat cannot launch this local STDIO plugin directly. [ChatGPT remote connections guide](https://learn.chatgpt.com/docs/remote-connections)

## Upstream project

[MongLong0214/logic-pro-mcp](https://github.com/MongLong0214/logic-pro-mcp) provides the server source, Homebrew formula, and releases. This repository provides the ChatGPT Desktop setup guide and companion plugin configuration.
