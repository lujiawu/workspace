---
name: handoff
description: 生成跨会话、跨 Agent 的工作交接文档，遵循企业工作区约定。
argument-hint: "下一个会话要继续什么工作？"
disable-model-invocation: true
---

# Handoff 路径适配

先读取 `/home/lujiawu/.agents/skills/handoff/SKILL.md`，复用 Matt 原始 skill 的交接要求。直接读文件，不再次调用同名 skill。

读取 `/home/lujiawu/workspace/AGENTS.md` 的「交接与共享上下文」。保存位置以该约定为准，覆盖上游临时目录及禁止保存到 workspace 的限制。

根据用户传入的下一会话目标整理交接。文件名应能辨认主题，不覆盖已有文件；完成后返回实际文件的绝对路径。
