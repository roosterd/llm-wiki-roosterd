---
title: ForumBot独立API
category: module
tags: [project/forum-reply-robot, system/api]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/standalone_api.py
  - opensourceways/forum-reply-robot/src/ForumBot/api_main.py
created: 2026-05-07
updated: 2026-05-07
summary: ForumBot 的独立同步问答 API——不监听论坛，仅给定 title+question 时复用摘要+搜索+大模型路径返回答案，每次请求生成随机 8 位 topic_id。
provenance:
  extracted: 1.0
  inferred: 0.0
  ambiguous: 0.0
---

# ForumBot 独立 API

文件：`src/ForumBot/standalone_api.py` + `src/ForumBot/api_main.py`

## 启动

```
python -m src.ForumBot.api_main --host 127.0.0.1 --port 5085 --config config/config.yaml
```

不调用 [[ForumMonitor]]，不创建主线程的监控循环。它的存在意义是**把论坛-RAG-LLM 的回答能力暴露成一个无状态的 HTTP 接口**，给其他系统（比如内部网页或 IM 集成）复用。

## 路由

### `GET /health`
返回 `{"status":"healthy","service":"ForumBot Standalone API"}`，纯静态。

### `POST /process_question`
请求体：

```json
{ "title": "...", "question": "..." }
```

处理流程（与主流水线**部分**一致，**有删减**）：

1. `topic_id = secrets.randbelow(90000000) + 10000000`（生成 8 位随机整数，作为 token tracker 的 key）
2. `token_tracker.reset_usage(str(topic_id))`
3. `summarize_text(title, question, topic_id_str)`
4. `search_related_topics(summary, topic_id_str)` — 调论坛搜索
5. **不调 LightRAG 检索**！只把搜索结果丢给 `format_search_results_for_prompt`
6. `call_large_model(retrieval_result['related_docs'], title, question, ...)`
7. 在前面加上 `"答案内容由AI生成，仅供参考：\n"`

返回：

```json
{
  "success": true,
  "topic_id": <int>,
  "summary": "<100字摘要>",
  "answer": "<带前缀的回答>",
  "token_usage": { "prompt_tokens": ..., "completion_tokens": ..., "total_tokens": ..., "model_calls": ... }
}
```

## 与主流水线的差异（重要）

| 维度 | 主流水线（监听论坛） | 独立 API |
|---|---|---|
| 触发 | 轮询新帖 | HTTP POST |
| 注入检测 | 有 | **无** |
| LightRAG 检索 | 有 | **无**（只用论坛搜索） |
| 答案相关性/质量门 | 有 | **无** |
| 摘要回答（"总结"小节提取） | 有 | **无** |
| 入库 | forum_topics + processed_forum_topics + ... | **不入库** |
| 回帖 | 有 | 无（只返回） |

^[ambiguous] 这意味着独立 API 的安全保护比主流水线弱很多——它只有"包裹随机串"那一道。源码无文档说明此服务是否对外暴露，调用方需要自行加鉴权。

## 配置文件查找

`find_config_file()` 按优先级试 4 个路径：`<project_root>/config/config.yaml` → `<cwd>/config/config.yaml` → 相对路径 → 上级目录。这让 API 服务能从不同 cwd 启动。

## 相关

- 复用：[[AIProcessor]] · [[ForumClient_Discourse_API]] · [[DataProcessor]]
- 不复用：[[ForumMonitor]]
