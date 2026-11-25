# pi-alert

[English](./README.md) | 简体中文

一个 [pi](https://github.com/badlogic/pi-mono) 扩展，在 Agent 回合结束时发送系统通知。

## 安装

从 GitHub 安装本分叉。npm 上的 `pi-alert` 由上游维护。

```bash
pi install git:github.com/ssdiwu/pi-alert
```

## 使用

安装扩展后，每当 Agent 回应完一个提示，系统通知就会自动触发。

通知标题使用项目根目录名（例如 `pi — pi-alert`），正文包含本次运行的活动摘要与耗时。

### 标题中的会话名

设置过会话名时，通知标题会带上当前 pi 会话名：

- 若用 `--name "fix-notify-bug"` 启动 pi，标题变为 `pi-alert · fix-notify-bug`（其中 `pi-alert` 是项目目录名）。
- 若没有设置会话名，标题回退为 `pi — <项目目录>`，同时扩展会把会话名默认设为项目目录，使后续 Agent 运行（以及 `/resume`）保持有意义的名称。

会话名可用 `--name` 显式指定，也可在 pi 内通过 `setSessionName` 设置，或让扩展在启动时自动命名。

通知正文按本次运行中信息量最大的活动摘要排序：

- 更新过的文件
- 其他工具调用
- 读取过的文件
- 通用完成提示兜底

通知投递先走终端通道，再回退到系统通知：

- **Ghostty**、**WezTerm**、**rxvt-unicode**：OSC 777 终端通知
- **iTerm2**：OSC 9 终端通知
- **Kitty**：OSC 99 终端通知
- **tmux**：在支持的外层终端下通过 passthrough 支持
- **macOS** 使用 `osascript` 显示原生通知。
- **Linux** 兜底：`libnotify` 的 `notify-send`
- **Windows** 兜底：PowerShell 配合 `System.Windows.Forms.NotifyIcon` 气泡通知
- **最终兜底**：所有通知通道都失败时用终端响铃（`BEL`）

## 平台支持

| 平台 | 终端原生通知 | 兜底方式 |
|---|---|---|
| macOS | 支持，限 Ghostty、iTerm2、WezTerm、Kitty、rxvt-unicode 等终端 | `osascript` |
| Linux | 支持，限 Ghostty、WezTerm、Kitty、rxvt-unicode 等终端 | `notify-send` |
| Windows | 目前不是主要通道 | PowerShell 气泡通知 |

终端原生通知要求 pi 运行在受支持的 TTY 终端里，并且相应环境变量可用。在 tmux 中运行时，`pi-alert` 会尝试识别外层客户端终端，并在开启 `allow-passthrough` 时通过 tmux passthrough 转发通知。若 tmux passthrough 不可用或没有识别到受支持的终端通道，`pi-alert` 回退到系统通知命令；系统通知命令也失败时，最终回退到终端响铃。

### Linux 注意事项

多数桌面 Linux 发行版已经带有 `notify-send`。如果没有，用发行版的包管理器安装。

示例：

```bash
sudo apt install libnotify-bin
sudo dnf install libnotify
sudo pacman -S libnotify
```

## 公开契约

- **扩展入口**：`index.ts` 导出默认函数 `alertExtension(pi: ExtensionAPI)`；`package.json` 通过 `pi.extensions` 注册它。
- **使用到的生命周期事件**：`session_start`（会话名默认值）、`agent_start`（重置本次运行状态）、`tool_execution_start` / `tool_execution_end`（记录活动）、`agent_end`（发送通知）。
- **通知内容**：标题为 `pi — <项目目录>` 或 `pi-alert · <会话名>`；正文是带耗时的简短活动摘要。提示内容、模型输出、文件路径、凭据等会话敏感信息绝不出现在通知里。
- **投递顺序**：终端原生 OSC 通知 → 平台通知命令（`osascript` / `notify-send` / PowerShell 气泡）→ 终端响铃（`BEL`）。失败时降级为「不发通知」，而不是让 Agent 会话崩溃。
- **每次运行一条通知**：单个 `agent_end` 事件最多产生一条通知；避免重复 handler 或重复来源。
- **导出的辅助函数**：`summarizeAgentEndMessages`、`mergeAlertSummaries`、`buildAlertTitle`、`buildAlertMessage`、`buildNotificationCommands`、`buildTerminalNotificationSequences`、`buildOsc777Sequence`、`buildOsc9Sequence`、`buildOsc99Sequences`、`wrapTmuxPassthroughSequence`、`sanitizeTerminalNotificationText`、`sendTerminalNotification`、`sendTerminalBell`、`detectTerminalNotificationTransport`、`detectTerminalNotificationTargetFromEnv`、`parseTmuxAllowPassthrough`、`escapeAppleScriptString`、`escapePowerShellString`、`buildWindowsNotificationScript`、`formatDuration` 导出供单元测试与复用；其签名属于内部实现，不是稳定 API。

## 开发

本包本地开发使用 Bun。

```bash
bun install
bun run lint
bun run typecheck
bun test
```

`bun run check` 会依次执行 lint、typecheck 和测试。测试用 Bun 内置测试运行器，覆盖各平台通知命令构造与转义辅助函数。

## 贡献

- **入口**：`index.ts`（扩展实现）、`tests/alert.test.ts`（行为测试）、`README.md` 与 `README-zh.md`（用户文档）、`AGENTS.md`（工程边界）、`doc/README.md`（文档导航）。
- **本地验证**：`bun install && bun run check`。CI（`.github/workflows/ci.yml`）在每个 PR 上跑 lint、typecheck 与测试。
- **行为变更的实测**：把当前检出加载进 Pi 会话，触发对应的结束事件，确认只出现一条通知、禁用态表现，以及不支持平台上的降级行为；未做真实系统通知实测时要明确说明。
- **文档同步**：同一次改动里更新 `README.md`（英文）与 `README-zh.md`（中文），两版保留全部技术细节，并保持页面顶部互链。
- **变更记录**　日常把用户可感知的变化写入本仓 `CHANGELOG-zh.md`，准备发布时按版本同步到英文 `CHANGELOG.md`。两份日志与中英文 README 一起随 npm 包发布。贡献者可在 PR 描述里写明用户影响。
- **边界**：通知中绝不能携带提示内容、模型输出、路径或凭据；平台通知失败必须降级为不发通知，而不是破坏会话。

## 许可证

MIT
