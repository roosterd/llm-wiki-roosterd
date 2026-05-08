---
title: ForumClient_Discourse_API
category: module
tags: [project/forum-reply-robot, system/api-client, tech/discourse]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/forum_client.py
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: ForumClient 是 forum-reply-robot 与 Discourse 论坛之间的胶水——拉话题列表、抓详情、发回帖、调论坛搜索 API、调 LightRAG 检索 API。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# ForumClient — Discourse 与检索的 HTTP 胶水

文件：`src/ForumBot/forum_client.py`（外加 `data_processor.py` 顶部的两个独立函数 `fetch_topic_details` / `fetch_all_forum_topics`，被 ForumClient 直接代理）。

## 接口

| 方法 | 调用的端点 | 用途 |
|---|---|---|
| `fetch_topic_details(topic_id)` | `GET {forum.base_url}/t/{id}.json` | 拉单帖完整内容（含 post_stream） |
| `fetch_all_forum_topics(...)` | `GET {forum.base_url}{category_path}.json` 或 `/latest.json` | 分页拉话题列表，按标签 + cutoff 过滤 |
| `reply_to_topic(topic_id, raw)` | `POST {posts.base_url}/posts.json` | 发回帖（机器人 API key + username） |
| `search_related_topics(keyword, ...)` | `POST {search.base_url}{search.endpoint}` | 论坛全文搜索（**不是 Discourse 内置 /search**，是定制的） |
| `retrieve_documents_for_topic(topic)` | `POST {retrieval.base_url}{query}` + `…/data` | LightRAG 检索（[[LightRAG]]） |

## 三组配置 base_url

config.yaml 用三个独立的 base_url 因为它们打到不同服务：

```yaml
forum.base_url        # Discourse 实例的论坛 API（读）
posts.base_url        # 同一个 Discourse 的写 API（带 Api-Key/Api-Username）
search.base_url       # 自建/上游搜索网关（不是 Discourse 原生）
retrieval.base_url    # LightRAG 服务
```

^[inferred] 把读写 base_url 分开，理论上允许通过反向代理给写接口加额外鉴权或限流。

## 标签 / 类目过滤

`fetch_all_forum_topics` 接收三个参数化键名 `tag_key` / `cutoff_date_key` / `category_path_key`：

- 默认值是 `required_tag` / `topic_cutoff_date` / `category_path`（标准回复轴）。
- 预审分支把它们改写为 `pre_audit_tag` / `pre_audit_cutoff_date` / `pre_audit_category_path`，复用同一函数走另一组配置。

这是个轻量的"参数化策略"——同一抓取函数被两条业务线复用。

## 搜索结果的分类规则

- `path` 以 `/t/topic` 开头 → 论坛内话题，前置 `forum.base_url`，提 topic_id 用于去重。
- `path` 以 `http` 开头 → 外链，原样保留。
- 否则 → 视为文档站路径，前置 `docs.base_url`，把空格替换成 `%20`。
- 含 `news` 的路径被过滤掉（硬编码）^[inferred]作者发现 news 帖噪声大。

## 错误处理

- 所有 HTTP 调用都 `verify=verify_ssl` 可关，timeout 默认 10–30 秒。
- 失败均 `logger.error` + 返回 `[]` / `None`，不抛。
- `fetch_topic_details` 失败时调用方会**返回不再处理后续帖**（`monitor.py:108`），这是个值得注意的行为：单帖详情拉不到就跳过整轮。

## 引用方

- [[ForumMonitor]] 是主消费者。
- [[ForumBot独立API]] 复用 `search_related_topics` 但不发回帖。
- 内部依赖：`data_processor.fetch_all_forum_topics` 才是真正实现，ForumClient 是薄壳。
