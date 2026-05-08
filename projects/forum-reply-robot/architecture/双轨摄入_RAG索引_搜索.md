---
title: 双轨摄入_RAG索引_搜索
category: architecture
tags: [project/forum-reply-robot, system/rag, system/ingestion]
sources:
  - opensourceways/forum-reply-robot/src/update_lightrag/full_data_init.py
  - opensourceways/forum-reply-robot/src/update_lightrag/increment_date_update_timer.py
  - opensourceways/forum-reply-robot/src/update_lightrag/forum_data_Fetcher.py
  - opensourceways/forum-reply-robot/src/ForumBot/forum_client.py
created: 2026-05-07
updated: 2026-05-07
summary: forum-reply-robot 有两套"找相关内容"的通道——LightRAG 知识图谱检索（离线每日增量索引）和 Discourse 搜索 API（在线实时），它们的结果在 prompt 里合流。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# 双轨摄入、RAG 索引与搜索

机器人同时使用两条"找相关内容"的通道，结果在 prompt 里合并：

| 通道 | 时效 | 输入 | 返回 | 负责代码 |
|---|---|---|---|---|
| **[[LightRAG]] 检索** | 索引离线同步 | `title + user_question` 拼成的 query | KG Entities / Relationships / DC Chunks 三段 JSON | [[LightRAGClient]] + [[ForumClient_Discourse_API#retrieve_documents_for_topic]] |
| **论坛搜索 API** | 实时 | 100 字摘要 | records 列表（title/textContent/path） | `ForumClient.search_related_topics` |

## 为什么两条

- **LightRAG** 擅长"跨文档的图谱关系"，能找出同一实体在不同帖里被讨论过；缺点是索引有延迟（每日 1 次）。
- **搜索 API** 直接打到论坛全文索引，一定能取到"刚发的帖子"。缺点是召回噪声多（过滤 `news` 路径是硬编码的）。

^[inferred] 设计动机是**拿搜索补索引的时效短板，拿 LightRAG 补搜索的语义短板**。

## 离线索引轴

两个入口：

### 全量初始化：`FullDataUpdate.update_full_data`
位于 `src/update_lightrag/full_data_init.py`。启动时触发：

1. 调 `LightRAGClient.is_lightrag_empty` 判空——**非空则不做初始化**，这是一个启动守卫。
2. 清理 `lightrag_root_dir`（但保留 `update_time` 文件）。
3. `ForumDataFetcher.get_all_forum_data` 分页抓全站话题写本地 JSON（`<safe_title>_<id>_topic.json`）。
4. 可选：`GitCodeFullFetcher.fetch_and_save_all_files` clone openUBMC/docs，提取 `docs/zh/development/**/*.md`，跳过 `images/` 目录。
5. 保存 `update_time` → 计算增量列表 → [[Filter_lightrag_过滤器|关键词过滤]] → [[ImageProcessor|图片处理]] → 逐个 POST `/documents/upload`。
6. 等 `is_all_file_processed` 返回 True 再清空本地。

### 每日增量：`UpdateLightRAGTimer` + `UpdateIncrementData.update_lightrag_task`
位于 `src/update_lightrag/increment_date_update_timer.py`。用 `schedule.every(N).day.at('18:00')` 跑（容器内 UTC = 东八区 02:00）。

关键增量策略：
- **论坛增量**：只抓 `bumped_at > last_update_time` 的主题；一旦遇到旧主题立即 return（分页有序）。
- **文档增量**：`GitCodeAPIIncrementFetcher.get_updated_files_by_commits` 调 GitCode REST API 拉取 `since=last_update_time` 的 commits，再用 `/compare/{base}...{head}` 拿变更文件。
- **删除流**：变更文件里 status 为 `deleted`/`removed` 的文件 → 查 `files_id_mapping` → 追加到 `delete_rag_files_id`。
- 删除 + 重新上传：保证 LightRAG 里的版本是最新 SHA。
- 调用前先用 `is_pipeline_status_busy` + `is_all_file_processed` 做门禁，忙则跳过本轮。

## 文件命名约定

抓到的每个话题保存为 `<safe_title>_<topic_id>_topic.json`，其中 safe_title 做了三步清洗：去非字母数字→下划线替换空格/连字符→截断到 140 字。GitCode 文档按 `docs/zh/development/...` 原路径用 `_` 连接做文件名。

这样做让 `compare_folder_with_mapping` 能只用文件名在本地 / LightRAG 间对齐。

## 与检索端的耦合

LightRAG 返回值里，`retrieve_documents_for_topic` 做了 2 次 HTTP：

```
POST /query        → "response" 字段，已是拼好的 prompt 片段
POST /query/data   → 含 chunks[].file_path 的结构化数据
```

之后 [[DataProcessor#format_search_results_for_prompt|`format_search_results_for_prompt`]] 用 `extract_json_blocks` 把 `response` 字符串里三段 \`\`\`json\`\`\` 代码块拆出来，分别标上 `-----Entities(KG)-----` / `-----Relationships(KG)-----` / `-----Document Chunks(DC)-----`。

^[inferred] 这说明 LightRAG 服务端返回的是"已经半格式化好的 prompt 片段"，本项目只是重排。

## 参考

- 外部服务：[[LightRAG]] · [[GitCode]]
- 代码：[[LightRAGClient]] · [[IncrementUpdateTimer]] · [[ForumClient_Discourse_API]]
- 运行时：每日 02:00（东八区）落任务；首次启动跑 `update_full_data`。
