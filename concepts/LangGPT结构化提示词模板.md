---
title: LangGPT结构化提示词模板
category: concept
tags: [system/llm, system/prompt-engineering]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/ai_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: 一种把 system prompt 拆成 Role/Background/Profile/Skills/Goals/Constrains/OutputFormat/Workflow 八段的结构化模板，常见于中文社区。
provenance:
  extracted: 0.4
  inferred: 0.6
  ambiguous: 0.0
---

# LangGPT 结构化提示词模板

[[forum-reply-robot]] 的 [[AIProcessor]] 多处使用了一种"语义化八段式"system prompt：

```
- Role: 论坛问题总结专家
- Background: 用户需要从复杂的论坛问题贴中快速提取核心问题...
- Profile: 你是一位经验丰富的论坛管理员...
- Skills: 你具备高效的文本分析能力...
- Goals: 从给定的论坛问题贴中，用一句话总结用户问题...
- Constrains: 总结必须准确、简洁，不超过100字符...
- OutputFormat: 一句话总结，不超过100字符。
- Input: ...
- Workflow:
  1. ...
  2. ...
```

这种风格在中文 LLM 社区被称为 **LangGPT** 提示词框架（云中江树等人推广）^[inferred]。

## 八段语义

| 段 | 作用 |
|---|---|
| Role | 一句话身份 |
| Background | 任务为什么存在、上下游 |
| Profile | 拟人化的"你是谁" |
| Skills | 该角色具备的能力 |
| Goals | 任务目标（区别于 Workflow 的"怎么做"） |
| Constrains | 硬约束、必须遵守的规则（含字数、格式、禁词） |
| OutputFormat | 输出严格结构（独立列出便于校验） |
| Workflow | 步骤化思考路径，鼓励"按步骤思考" |

## 在本仓库中的使用

`ai_processor.py` 里的 5 个独立 prompt 模板（`summarize_text`、`check_prompt_injection`、`check_answer_relevance`、`check_answer_quality`、`call_large_model`）都遵循这种风格——硬编码进字符串字面量。

`summarize_answer` 是个例外，它是简短的"原样提取章节内容"指令，不走八段式。

## 价值与限制

- **价值**：每个段都是显式标记，方便后续维护时只改一段（比如换 OutputFormat 不动 Goals）。
- **限制**：模板很长，每次调用都消耗 token。`check_prompt_injection` 这种只要 yes/no 的判定，硬塞八段进去其实浪费上下文 ^[inferred]。

## 跨项目展望

`discourse` 项目本身没有 LLM 调用，所以这个概念目前仅 `forum-reply-robot` 一家在用。如果将来有更多 LLM-driven 工具加入 wiki，应该把这页升级为更一般的"提示词风格选择"页。
