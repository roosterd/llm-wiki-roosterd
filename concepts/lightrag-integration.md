---
title: LightRAG集成
category: concept
tags:
  - rag
  - 检索
  - 文档索引
  - 知识图谱
summary: LightRAG客户端集成，支持文档上传、删除、状态监控，具备管道感知操作和分页文档管理能力。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/update_lightrag/lightrag_client.py
provenance:
  extracted: 0.90
  inferred: 0.10
  ambiguous: 0.0
---

# LightRAG集成

LightRAG客户端用于检索增强生成(RAG)，提供文档生命周期管理功能。

## 核心操作

### 文档上传

```python
upload_document(file_path, api_url, api_key=None)
upload_all_documents_from_file(file_list_path, api_url)
```

- 从列表文件读取文件路径
- 上传前等待管道空闲
- 逐文档跟踪上传状态

### 文档删除

```python
delete_document(doc_id, api_url)
delete_document_from_file(file_list_ids, api_url)
```

- 从ID列表批量删除
- 删除前检查管道状态
- 可选择保留或删除物理文件

### 状态监控

```python
is_pipeline_status_busy(api_url)      # 检查管道状态
wait_for_pipeline_status_not_busy()   # 阻塞等待空闲
is_lightrag_empty(api_url)            # 检查是否有文档
is_all_file_processed(api_url)        # 检查处理是否完成
```

## 管道感知

操作必须等待管道空闲状态。忙碌管道无法处理新的上传/删除操作。

```python
while is_pipeline_status_busy(api_url):
    time.sleep(1)
```

## 分页支持

```python
get_filename_id_mapping_from_lightrag(base_url, limit=50)
```

- 分页获取文档列表（每页至少10条）
- 提取 `file_path` → `id` 映射关系
- 保存映射到本地JSON文件

## 配置参数

从 `config.yaml` 读取：

```yaml
lightrag_paths:
  rag_data_dir: /path/to/rag/data
  files_id_mapping: /path/to/mapping.json
retrieval:
  base_url: https://lightrag-api.example.com
  verify_ssl: true
```

## 与论坛回复机器人的集成

- `FullDataUpdate` 执行全量数据初始化
- `UpdateLightRAGTimer` 运行定时增量更新
- 检索端点为AI回答提供上下文

## 相关

- [[projects/forum-reply-robot]]
- [[concepts/retrieval-augmented-generation]]
- [[concepts/document-lifecycle-management]]
- [[synthesis/LightRAG-×-内容迁移]] — 与内容迁移工具的对比