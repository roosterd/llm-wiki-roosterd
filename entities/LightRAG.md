---
title: LightRAG
category: entity
type: tool
tags: [tech/rag, tech/knowledge-graph, system/llm]
sources:
  - opensourceways/forum-reply-robot/src/update_lightrag/lightrag_client.py
  - opensourceways/forum-reply-robot/src/ForumBot/forum_client.py
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: LightRAG 是一个 RAG 服务，把文档解析成 Knowledge Graph + Document Chunks 双轨索引，提供文档管理 + 检索 HTTP API。
provenance:
  extracted: 0.6
  inferred: 0.4
  ambiguous: 0.0
---

# LightRAG

LightRAG 是一个 RAG 服务，把文档解析成 **Knowledge Graph (KG) + Document Chunks (DC)** 双轨索引。在本知识库内目前只有 [[forum-reply-robot]] 直接使用它。

## 在 forum-reply-robot 里的角色

服务部署在外部主机（地址见 `config.retrieval.base_url` 和 `config.lightrag_paths.*`），机器人以 HTTP 客户端身份访问。

### 写入端（[[LightRAGClient]]）

| 端点 | 用途 |
|---|---|
| `POST /documents/upload` | 单文件上传，返回 `track_id` |
| `DELETE /documents/delete_document` | 删单文件，可选保留物理文件 |
| `POST /documents/paginated` | 分页拉文档列表，返回 `documents[].id, file_path` 和 `status_counts.{pending,processing,...}` |
| `GET /documents/pipeline_status` | 看 `busy` 字段，作并发门禁 |

### 检索端（[[ForumClient_Discourse_API#retrieve_documents_for_topic]]）

| 端点 | 用途 |
|---|---|
| `POST /query` | 拿到 `response` 字段——已经拼好的 prompt 片段（含 KG/DC 三段 \`\`\`json\`\`\` 块） |
| `POST /query/data` | 拿到结构化数据，含 `data.chunks[].file_path` 等 |

请求体关键字段：`only_need_prompt`、`only_need_context`、`top_k`、`chunk_top_k`、`enable_rerank`。

## 返回值约定（推断）

`/query` 返回的 `response` 是一段长字符串，里面有三段独立的 ```` ```json ```` 块，按顺序为：

1. **Entities (KG)**：从文档抽出的实体节点
2. **Relationships (KG)**：实体间关系
3. **Document Chunks (DC)**：原始文档片段，带 `file_path` 等元数据

forum-reply-robot 的 [[DataProcessor#format_search_results_for_prompt]] 用 `extract_json_blocks` 把这三段拆开重排成有显式分节标题的格式喂给主模型 ^[inferred]。

## 重要事实

- 本仓库**不包含** LightRAG 服务端代码——只是个 HTTP 客户端。
- 异步索引：上传文档后不立即可查询，要轮询 `pipeline_status`。
- `delete_file=False` 时只删索引保留磁盘文件，与本项目"先删后传"的更新模式配合。

## 与 [[discourse]] 项目的关系

discourse 项目本身没有引用 LightRAG —— 它只关心论坛部署和迁移工具。RAG 是 forum-reply-robot 这一侧的"价值添加层"，对 discourse 论坛实例本身透明。
