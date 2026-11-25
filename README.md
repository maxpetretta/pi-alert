# pi-alert

English | [简体中文](./README-zh.md)

A [pi](https://github.com/badlogic/pi-mono) extension that sends a system notification when the agent ends its turn.

## Install

Install this fork from GitHub. The `pi-alert` package on npm is maintained by upstream.

```bash
pi install git:github.com/ssdiwu/pi-alert
```

## Usage

Install the extension and notifications will fire automatically whenever the agent finishes responding to a prompt.

Notifications use the project root directory in the title (for example `pi — pi-alert`) and include an activity summary with elapsed time in the body.

### Session name in the title

The notification title includes the current pi session name when one is set:

- If you start pi with `--name "fix-notify-bug"`, the title becomes `pi-alert · fix-notify-bug` (where `pi-alert` is the project directory name).
- If no session name is set, the title falls back to `pi — <project-directory>` and the extension will default the session name to the project directory so that subsequent agent runs (and `/resume`) keep a meaningful name.

Set the name explicitly with `--name`, from inside pi via `setSessionName`, or let the extension auto-name the session on startup.

Alert text prioritizes the most useful activity summary from the completed run:

- updated files
- other tool calls
- read files
- generic completion fallback

Notification delivery is terminal-first, with OS fallback:

- **Ghostty**, **WezTerm**, and **rxvt-unicode**: OSC 777 terminal notifications
- **iTerm2**: OSC 9 terminal notifications
- **Kitty**: OSC 99 terminal notifications
- **tmux**: supported via passthrough to supported outer terminals
- **macOS** fallback: `osascript` displays a native notification.
- **Linux** fallback: `notify-send` from `libnotify`
- **Windows** fallback: PowerShell and a `System.Windows.Forms.NotifyIcon` balloon notification
- **Final fallback**: terminal bell (`BEL`) when no notification transport succeeds

## Platform support

| Platform | Terminal-native notifications | Fallback |
|---|---|---|
| macOS | Yes, in supported terminals such as Ghostty, iTerm2, WezTerm, Kitty, and rxvt-unicode | `osascript` |
| Linux | Yes, in supported terminals such as Ghostty, WezTerm, Kitty, and rxvt-unicode | `notify-send` |
| Windows | Not the primary path today | PowerShell balloon notification |

Terminal-native notifications require pi to be running inside a supported TTY terminal with the expected environment variables available. When running inside tmux, `pi-alert` attempts to detect the outer client terminal and forwards notifications through tmux passthrough when `allow-passthrough` is enabled. If tmux passthrough is unavailable or no supported terminal transport is detected, `pi-alert` falls back to the platform notification command, and finally to a terminal bell when no notification command succeeds.

### Linux notes

Most desktop Linux setups already have `notify-send`. If yours does not, install it with your distro package manager.

Examples:

```bash
sudo apt install libnotify-bin
sudo dnf install libnotify
sudo pacman -S libnotify
```

## Public contract

- **Extension entry** — `index.ts` exports a default `alertExtension(pi: ExtensionAPI)` function; `package.json` registers it through `pi.extensions`.
- **Lifecycle events used** — `session_start` (session-name default), `agent_start` (run state reset), `tool_execution_start` / `tool_execution_end` (activity tracking), `agent_end` (send the notification).
- **Notification content** — the title is `pi — <project-directory>` or `pi-alert · <session-name>`; the body is a short activity summary with elapsed time. Prompts, model output, file paths, credentials, and other session-sensitive content never appear in the notification.
- **Delivery order** — terminal-native OSC notification → platform notification command (`osascript` / `notify-send` / PowerShell balloon) → terminal bell (`BEL`). Failures degrade to "no notification" instead of breaking the agent session.
- **One notification per run** — a single `agent_end` event produces at most one notification; repeated handlers or duplicate sources are avoided.
- **Exported helpers** — `summarizeAgentEndMessages`, `mergeAlertSummaries`, `buildAlertTitle`, `buildAlertMessage`, `buildNotificationCommands`, `buildTerminalNotificationSequences`, `buildOsc777Sequence`, `buildOsc9Sequence`, `buildOsc99Sequences`, `wrapTmuxPassthroughSequence`, `sanitizeTerminalNotificationText`, `sendTerminalNotification`, `sendTerminalBell`, `detectTerminalNotificationTransport`, `detectTerminalNotificationTargetFromEnv`, `parseTmuxAllowPassthrough`, `escapeAppleScriptString`, `escapePowerShellString`, `buildWindowsNotificationScript`, `formatDuration` are exported for the unit tests and reuse; their signatures are internal and not a stable API.

## Development

This package uses Bun for local development.

```bash
bun install
bun run lint
bun run typecheck
bun test
```

`bun run check` runs lint, typecheck, and tests in one go. The test suite uses Bun's built-in test runner and covers the platform-specific notification command builders and escaping helpers.

## Contributing

- **Entry points** — `index.ts` (extension implementation), `tests/alert.test.ts` (behavior tests), `README.md` and `README-zh.md` (user documentation), `AGENTS.md` (engineering boundaries), `doc/README.md` (documentation navigation).
- **Local verification** — `bun install && bun run check`. CI (`.github/workflows/ci.yml`) runs lint, typecheck, and tests on every pull request.
- **Manual check for behavior changes** — load the checkout into a Pi session, trigger the matching end event, and confirm exactly one notification, the disabled state, and the fallback on unsupported platforms. If no real system-notification test was run, say so explicitly.
- **Documentation sync** — update `README.md` (English) and `README-zh.md` (Chinese) in the same change and keep every technical detail in both. The two files are linked at the top of each page.
- **Change log** — maintainers record user-visible changes in `CHANGELOG-zh.md` and translate them into `CHANGELOG.md` when preparing each release. Both changelogs ship alongside the English and Chinese READMEs. Contributors may describe user impact in the pull request.
- **Boundaries** — notifications must never carry prompt text, model output, paths, or credentials; a failing platform notification must degrade to no notification rather than breaking the session.

## License

MIT
