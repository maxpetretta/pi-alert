# pi-alert 文档入口

本文件只做导航，不承载规格。现行正文各自只有一份。

## 现行依据

| 内容 | 位置 |
|---|---|
| 安装、用法、session name 机制、通知文本优先级、平台支持、开发命令 | `../README.md` |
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
- `CHANGELOG.md` 尚未创建（`AGENTS.md` 约定用户可感知变化才进入）。
