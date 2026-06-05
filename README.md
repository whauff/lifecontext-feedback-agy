# lifecontext-feedback-agy

这是一个为 **Antigravity (agy)** 适配的 LifeContext 每日协作日记记录与上下文反哺技能 (Skill)。

## 🎯 简介

本技能（Skill）旨在帮助 Agent (Antigravity/agy) 在与用户进行一天的深度协作后：
1. **自动收集协作痕迹**（evidence），基于设备主机名（如 `Yangs-Mac-mini` -> `macmini`）进行设备标识匹配。
2. **规范化写入日记**：按照 [LifeContext 说明书](https://github.com/whauff/LifeContext) (或本地 `~/LifeContext/README.md`) 的规范，在 `~/LifeContext/agent_diary/YYYY-MM/` 下以 `YYYY-MM-DD-agy-device.md` 格式追加记录。
3. **安全反哺提议**：分析今日协作，以 RFC 的提案格式向用户提请更新核心上下文文件（如 `01_current.md`, `02_projects.md` 等），只有得到用户确认后才进行最小修改。

## 🚀 安装与使用

对于使用 Antigravity 的用户，您可以将本项目中的 `SKILL.md` 拷贝到您本地的技能目录中：

```bash
mkdir -p ~/.gemini/skills/lifecontext-feedback
cp SKILL.md ~/.gemini/skills/lifecontext-feedback/SKILL.md
```

然后，您可以使用以下命令在本地注册一个凌晨定时触发的 cron 提醒（或由 agy 执行该 schedule 工具）：

```text
/schedule Cron="20 0 * * *" Prompt="每日日记提醒（凌晨触发）..."
```

或在日常会话结束前直接手工提醒它：`agy，帮我记一下今天的日记。`
