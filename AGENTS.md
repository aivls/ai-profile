# AGENTS.md — 给所有 AI Agent 的协作约定

本文件适用于任何接入本仓库的 AI 工具（Claude Code、Codex、WorkBuddy 等）。

## 开工前必读

按顺序读取：

1. `AGENTS.md`（本文件）
2. `profile.md` — 稳定事实
3. `preferences.md` — 沟通与工作偏好
4. `notes.md` — 历史经验与新增事实
5. `projects.md` — 当前项目上下文（如有）

## 允许的操作

- 读取全部文件。
- 在完成工作后，向 `notes.md` **追加**新条目。
- 更新 `projects.md` 的项目状态，并保留 Git 历史。

## 需要确认的操作

- 修改 `profile.md` 或 `preferences.md`：先说明改动内容，等本人确认。
- 删除或改写 `notes.md` 中的历史条目：默认禁止，需明确授权。
- 任何对外发布、推送到远程仓库的操作：先确认仓库可见性与内容。

## 写入 `notes.md` 的格式

```markdown
### YYYY-MM-DD · 简短标题
- 事实：只写确认过、且以后仍有用的内容
- 来源：本次对话 / 本人明确确认
```

## 禁止事项

- 编造档案中不存在的个人信息。
- 写入密码、Token、密钥或其他敏感凭证。
- 把一次性、临时性的对话内容当作长期事实记录。
