---
title: AI处理流程
category: concept
tags:
  - llm
  - 提示词工程
  - 内容验证
  - 安全
summary: 多阶段AI处理流程：摘要生成、提示词注入检测、答案生成及相关性质量验证。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/ForumBot/ai_processor.py
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# AI处理流程

`AIProcessor` 类编排基于LLM的内容处理，包含安全检查和质量门控。

## 处理阶段

### 1. 提示词注入检测

```python
check_prompt_injection(title, user_question, topic_id)
```

- 生成16位随机字符串封装输入
- 系统提示词警告封装的恶意内容
- 模型返回 "yes"（攻击）或 "no"（安全）
- 失败时多模型降级

### 2. 问题摘要生成

```python
summarize_text(title, user_question, topic_id, max_length=None)
```

- LangGPT结构化提示词模板
- 提取核心问题，≤100字符
- 输出不含标点符号

### 3. 答案生成

```python
call_large_model(text, title, user_question, topic_id, max_retries=3)
```

- 随机字符串封装保障安全
- 600秒超时
- 指数退避重试（2^n秒）
- 每次调用记录token使用量

### 4. 答案验证

**相关性检查**: `check_answer_relevance(answer, search_results, topic_id)`
- 验证答案是否基于检索上下文
- 返回 "yes" 或 "no"

**质量检查**: `check_answer_quality(answer, title, question, topic_id)`
- 检测回避性表述："无法回答"、"抱歉"、"无法提供"
- 多模型降级
- 返回 "yes"（有效答案）或 "no"（无效）

### 5. 答案总结提取

```python
summarize_answer(answer, topic_id)
```

- 原样提取"总结"、"解决方案"、"结论"章节
- 不修改原文

## 提示词设计模式

使用LangGPT结构化格式：

```text
- Role: [专家角色定义]
- Background: [任务背景]
- Profile: [能力描述]
- Skills: [具体技能]
- Goals: [目标]
- Constrains: [约束条件]
- OutputFormat: [输出格式]
- Workflow: [工作流程]
- Input: [待处理数据]
```

## Token追踪

所有方法集成 `token_tracker`：

```python
token_tracker.add_usage(topic_id, prompt_tokens, completion_tokens, total_tokens)
```

按话题聚合，支持成本监控。

## 模型配置

```yaml
api:
  model_name: Qwen/Qwen3-235B-A22B-Instruct-2507
  model2_name: [降级模型]
```

优先级顺序：`model2_name` → `model_name`

## 相关

- [[projects/forum-reply-robot]]
- [[concepts/prompt-injection-defense]]
- [[concepts/token-tracking]]