# pi-alert — Agent 规范

## 文件职责与阅读顺序

- 本文件只记录扩展长期边界；安装、配置和当前行为以 `README.md`、`README-zh.md`、`package.json`、源码与测试为准。`doc/README.md` 只是文档导航入口，不承载规格。
- `README.md` 是英文入口，`README-zh.md` 是中文入口，两份在顶部互链，内容保持语义同步；安装、配置、平台支持、公开契约与开发方式变化时，在同一次改动中更新两版，保留全部技术细节。
- 修改前读取通知入口、session name 处理和相关测试，不复制功能快照。

## 项目边界

- 只在 Pi 公开生命周期事件上发送系统通知，不读取或解析其他扩展私有状态。
- 通知标题和正文不得泄露 prompt、模型输出、路径、凭据或其他会话敏感内容。
- 平台通知能力属于系统边界；失败要降级为无通知而不是让 agent 会话崩溃。
- 保持单次事件单次通知，避免重复 handler 或重复加载来源。
- 只有真实重复或明确契约时才增加平台抽象；调试日志默认关闭并可一次清理。

## 验证

```bash
bun run check
```

行为变更还需临时加载当前仓库，触发对应结束事件并检查一次通知、禁用态和不支持平台降级；未做系统通知实测时明确说明。

## 文档与 Git

- 事件、配置、隐私或安装行为变化时同步 `README.md` 与 `README-zh.md`；公开贡献入口（开发、验证命令、公开接口约束）写在 README 的 Contributing 节，`doc/README.md` 顶部提供英文贡献者导航，内部中文与历史内容保留。
- 两份变更日志都在本 GitHub 仓库维护。`CHANGELOG.md` 是英文发布记录，`CHANGELOG-zh.md` 是中文日常记录。两份只写用户可感知事实，不倒填未发布版本。
- 日常用中文把已完成的用户可感知变化写入 `CHANGELOG-zh.md`；准备发布（release）时按版本把同一版本的用户可感知条目同步进英文 `CHANGELOG.md`，两份都保留该版本记录，并核对版本、日期与 issue 链接。
- `README.md` 是英文默认版（npm 默认展示），`README-zh.md` 是同包附带的中文版；两份 README 与两份 changelog 都随 npm 包发布。发布前用 `npm pack --dry-run --ignore-scripts --json` 核对清单包含 `README.md`、`README-zh.md`、`CHANGELOG.md`、`CHANGELOG-zh.md`。
- 未经用户明确要求，不执行 commit、push、tag 或 npm publish。
