---
title: Token使用量追踪
category: topic
tags: [project/forum-reply-robot, system/observability]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/token_tracker.py
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: 全局单例 token_tracker 按 topic_id 累加 prompt/completion/total tokens 和 model_calls，最终落到 PostgreSQL 的 consume_tokens_topic 表。
provenance:
  extracted: 1.0
  inferred: 0.0
  ambiguous: 0.0
---

# Token 使用量追踪

文件：`src/ForumBot/token_tracker.py`

## 数据模型

模块底部 `token_tracker = TokenTracker()` 创建模块级单例。内部状态：

```python
self.token_usage: dict[str_or_int_topic_id, {
    'prompt_tokens': int,
    'completion_tokens': int,
    'total_tokens': int,
    'model_calls': int     # 每次 add_usage 自增 1
}]
```

## 接口

| 方法 | 行为 |
|---|---|
| `reset_usage(topic_id)` | 把该 topic 重置为四个 0 |
| `add_usage(topic_id, prompt, completion, total)` | 累加，第一次自动 reset；同时把 `model_calls += 1` |
| `get_usage(topic_id)` | 拿 dict（缺省返回四个 0 的 dict） |
| `get_all_usage()` | 拿全量 dict |

## 调用点

每个会调 LLM 的位置都在成功响应后追加：

- [[AIProcessor]] 的 6 个方法（`summarize_text`、`check_prompt_injection`、`check_answer_relevance`、`check_answer_quality`、`call_large_model`、`summarize_answer`）
- [[ImageProcessor]]（仅主流水线版本，update_lightrag 下的 [[ImageProcessor|另一个 ImageProcessor]] 不记录）

调用模式都长一样：

```python
if topic_id and hasattr(response, 'usage'):
    token_tracker.add_usage(
        topic_id,
        prompt_tokens=response.usage.prompt_tokens if hasattr(...) else 0,
        ...
    )
```

`hasattr` 兜底是因为不同 OpenAI 兼容服务返回的 usage 字段并不总是齐的。

## 落库

[[ForumMonitor#_process_new_topics]] 在每个 topic 处理结束时（无论是发回帖还是被质量门拦下）调用 `data_processor.save_token_usage_to_db(topic_id, token_usage)`，把内存里的累计写到 `consume_tokens_topic` 表（[[数据库表结构]]）。

## 内存泄漏隐患

`TokenTracker` 不会自动清理，整个进程生命周期内 `token_usage` 字典只增不减。^[inferred] 在长期运行的容器里这是潜在的内存增长源（每个 topic_id 是个 4-int 的 dict，单条很小，但理论上无限累积）。可以考虑在 `save_token_usage_to_db` 之后 `reset_usage(topic_id)` 或 `del`，源码里没做。

## 单进程假设

它是模块级单例，不跨进程也不跨容器。如果将来横向扩展多容器跑同一个论坛，需要替换为 Redis 计数器之类的共享状态 ^[inferred]。

## 相关

- [[AIProcessor]] · [[ImageProcessor]] · [[DataProcessor]]
- 表：`consume_tokens_topic`（详见 [[数据库表结构]]）
