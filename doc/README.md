# pi-alert 文档入口

## English navigation for contributors

| I want to… | Go to |
|---|---|
| Install and use the extension | [../README.md](../README.md) (English) · [../README-zh.md](../README-zh.md) (Chinese) |
| Understand the public contract (events, notification content, delivery order) | [README.md → Public contract](../README.md#public-contract) · [README-zh.md → 公开契约](../README-zh.md#公开契约) |
| Develop and verify locally | [README.md → Development](../README.md#development) — `bun install && bun run check` |
| Contribute a change | [README.md → Contributing](../README.md#contributing) · [README-zh.md → 贡献](../README-zh.md#贡献) |
| Know the engineering boundaries | [../AGENTS.md](../AGENTS.md) (Chinese, internal) |
| Browse the docs | [doc/README.md](./README.md) |

Documentation navigation only — this file carries no specification. The current behavior is defined by the implementation and the tests.

## 现行依据

| 内容 | 位置 |
|---|---|
| 安装、用法、session name 机制、通知文本优先级、平台支持、开发命令 | `../README.md`（英文）、`../README-zh.md`（中文） |
| 长期边界（文件职责、项目边界、验证、文档与 Git） | `../AGENTS.md` |
| 包元数据与脚本 | `../package.json` |

## 源码与测试

- 通知实现：`../index.ts`
- 测试：`../tests/alert.test.ts`（`bun test`）

## 决策与历史

- 无独立决策档案。边界决定在 `../AGENTS.md`；行为取舍（如通知降级链）见 `../README.md`。
- 无 `doc/references/`；来源、验证与历史阶段不在仓库内，只存在于 Git 提交历史（如 `cefbc64` 通知标题加 session name、`4b5cb05` 入口上移到根目录），用 `git log` 查看。

## 当前执行状态

- 无 `PLAN.md`。
- 根目录的 `CHANGELOG.md`（英文）与 `CHANGELOG-zh.md`（中文）都在本仓维护。日常用中文记录用户可感知的变化，准备发布时按版本同步英文，两份都随 npm 包发布。
