---
title: Filter_lightrag_过滤器
category: module
tags: [project/forum-reply-robot, system/rag]
sources:
  - opensourceways/forum-reply-robot/src/update_lightrag/filter.py
created: 2026-05-08
updated: 2026-05-08
summary: src/update_lightrag/filter.py 的小工具，按 config.filter_keywords 把不该上传到 LightRAG 的文件名从 new_rag_files.txt 中剔除。
provenance:
  extracted: 1.0
  inferred: 0.0
  ambiguous: 0.0
---

# Filter（LightRAG 上传过滤器）

文件：`src/update_lightrag/filter.py`

`Filter.filter_upload_files()` 在 [[IncrementUpdateTimer|增量同步]] 与 [[双轨摄入_RAG索引_搜索|FullDataUpdate]] 流水线中位于"图片处理"之前、"上传 LightRAG"之前的位置。

## 行为

```python
new_files_path = config['lightrag_paths']['new_rag_files']
filter_keywords = config.get('filter_keywords', [])

if not filter_keywords:
    logger.warning("filter_keywords 未配置或为空，跳过过滤逻辑")
    return

with open(new_files_path) as f:
    file_paths = [line.strip() for line in f.readlines() if line.strip()]

filtered = [p for p in file_paths if not any(kw in p for kw in filter_keywords)]

with open(new_files_path, 'w') as f:
    for p in filtered:
        f.write(p + "\n")
```

逻辑很简单：在 `new_rag_files.txt` 里，文件路径中**包含**任一关键字的就丢掉（子串匹配，区分大小写）。其余写回原文件。

## 设计意图

^[inferred] 用来排除不应被 LightRAG 索引的文件 —— 比如某些被 `ForumDataFetcher`（`src/update_lightrag/forum_data_Fetcher.py`）拿到但作者不想被机器人引用的内容（涉密帖、内部公告、tag-test 占位帖）。

`filter_keywords` 是平铺字符串列表，没有正则、没有否定，是最低成本的"黑名单"。

## 安全/正确性盲区

- **大小写敏感**：`KW` 与 `kw` 不能互相匹配，需要在 keyword 列表里同时列出两种。
- **子串匹配**：`config.filter_keywords=['test']` 会误伤 `latest.json`、`testing.md`。
- **未配置时跳过**：空列表会发 warning，但流水线继续——不是错误。

## 调用方

- `FullDataUpdate.update_full_data`（`src/update_lightrag/full_data_init.py`）
- `UpdateIncrementData.update_lightrag_task`（`src/update_lightrag/increment_date_update_timer.py`）

参见 [[双轨摄入_RAG索引_搜索]] 里"过滤上传文件"步骤。

## 相关

- [[LightRAGClient]] · [[IncrementUpdateTimer]]
