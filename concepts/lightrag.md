---
title: LightRAG
category: concepts
tags: [rag, retrieval, knowledge-graph, llm]
sources: [/home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/update_lightrag/lightrag_client.py]
summary: 检索增强生成(RAG)系统，通过知识图谱和文档分块提供上下文检索
updated: 2026-04-28T19:55:00+08:00
provenance: {extracted: 0.6, inferred: 0.4, ambiguous: 0.0}
---

# LightRAG

LightRAG是一个检索增强生成(RAG)系统，用于为LLM提供上下文信息。^[inferred]

## 核心能力

LightRAG客户端 (`lightrag_client.py`) 提供以下功能:^[extracted]

### 文档管理

- **上传文档**: `upload_document()` / `upload_all_documents_from_file()`
- **删除文档**: `delete_document()` / `delete_document_from_file()`
- **状态查询**: 分页获取文档列表、检查处理状态

### 状态监控

- **管道状态**: `is_pipeline_status_busy()` - 检查索引管道是否忙碌
- **等待空闲**: `wait_for_pipeline_status_not_busy()` - 阻塞等待管道空闲
- **数据检查**: `is_lightrag_empty()` - 检查是否有数据

### 映射管理

- **文件ID映射**: `get_filename_id_mapping_from_lightrag()` - 获取文件路径与文档ID的映射关系
- **本地缓存**: 映射关系保存到本地JSON文件

## API接口

LightRAG服务提供以下端点:^[extracted]

| 端点 | 功能 |
|---|---|
| `/documents/upload` | 上传文档 |
| `/documents/delete_document` | 删除文档 |
| `/documents/paginated` | 分页查询文档 |
| `/documents/pipeline_status` | 获取管道状态 |
| `/query` | 查询检索 |

## 使用模式

在forum-reply-robot中，LightRAG用于:^[extracted]

1. **初始化**: `FullDataUpdate` 全量数据初始化
2. **增量更新**: `UpdateLightRAGTimer` 定时增量更新
3. **检索**: `retrieve_documents_for_topic()` 为帖子检索相关文档

## 检索流程

```
帖子查询 → LightRAG检索 → 返回:
  - response: 检索上下文文本
  - chunks: 文档分块信息 (含file_path)
  - knowledge graph links
```

## 配置参数

| 参数 | 说明 |
|---|---|
| `top_k` | 返回文档数量 |
| `chunk_top_k` | 返回分块数量 |
| `enable_rerank` | 启用重排序 |
| `only_need_context` | 只返回上下文 |

## 相关项目

- [[projects/forum-reply-robot|Forum Reply Robot]] - 主要应用场景
- [[concepts/ai-processing-pipeline|AI Processing Pipeline]] - 与检索结合的AI处理