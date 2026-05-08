---
title: Token追踪
category: concept
tags:
  - token追踪
  - 成本监控
  - llm
  - 指标
summary: 按话题聚合LLM API调用的token使用量，追踪prompt tokens、completion tokens和总消耗。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/ForumBot/token_tracker.py
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# Token追踪

`token_tracker` 模块按话题聚合token使用量，用于成本监控。

## 使用记录

```python
token_tracker.add_usage(
    topic_id,
    prompt_tokens=N,
    completion_tokens=M,
    total_tokens=N+M
)
```

在 `AIProcessor` 的每次LLM API响应后调用。

## 获取统计

```python
token_tracker.get_usage(topic_id)
# 返回: {'prompt_tokens', 'completion_tokens', 'total_tokens'}
```

## 数据库存储

```python
data_processor.save_token_usage_to_db(topic_id, token_usage)
```

持久化到 `consume_tokens_topic` 表。

## 集成点

| 方法 | 记录用途 |
|---|---|
| `summarize_text()` | 摘要生成 |
| `check_prompt_injection()` | 安全检查 |
| `check_answer_relevance()` | 相关性验证 |
| `check_answer_quality()` | 质量门控 |
| `call_large_model()` | 答案生成 |
| `summarize_answer()` | 答案提取 |

## 相关

- [[projects/forum-reply-robot]]
- [[concepts/ai-processing-pipeline]]