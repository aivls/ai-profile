# AI 个人档案 · AI Profile

一份跨 AI 工具、跨设备通用的个人档案模板。目标是让任何接入 GitHub 的 Agent 在工作前读取它，就能按本人的背景和习惯做事；所有改动都有版本记录，可一键回退。

> 当前状态：已推送到 GitHub（公开），个人内容待补充。标记 `【待填写】` 的字段需由本人确认后补全。
>
> 仓库地址：https://github.com/aivls/ai-profile

## 文件结构

| 文件 | 用途 | 更新规则 |
| --- | --- | --- |
| `AGENTS.md` | 给所有 AI Agent 的读取与写入约定 | 稳定，不常改 |
| `profile.md` | 稳定事实：称呼、背景、长期目标 | 需本人确认后修改 |
| `preferences.md` | 工作与沟通偏好、明确禁忌 | 需本人确认后修改 |
| `notes.md` | 追加式记录：新学到的持久事实与经验 | Agent 可直接追加，不删除历史 |
| `projects.md` | 当前项目索引与状态 | 可更新，保留变更记录 |

## AI 使用约定

1. 开工前按 `AGENTS.md` → `profile.md` → `preferences.md` → `notes.md` 的顺序读取。
2. 只把**持久、可复用**的信息写入 `notes.md`；临时进展不写。
3. 不编造档案中没有的个人信息；缺信息时直接询问。
4. 修改 `profile.md` / `preferences.md` 前先向本人确认。
5. 每次变更用 Git 提交，提交信息说明改了什么、为什么。

## 维护建议

- 每月回看一次 `notes.md`，把已稳定的结论提炼到 `profile.md` / `preferences.md`。
- 不要把密码、Token、隐私联系方式写入本仓库。
- 若仓库设为公开，推送前再次检查全部内容是否可公开。

## 填写进度

- [x] `profile.md`（称呼、城市/时区、职业、长期目标已填；已知约束暂缺）
- [x] `preferences.md` 中已确认的个性化部分（输出格式、明确禁忌仍待填写）
- [x] `projects.md`
- [x] 决定仓库可见性：公开
- [x] 推送到 GitHub（https://github.com/aivls/ai-profile）
