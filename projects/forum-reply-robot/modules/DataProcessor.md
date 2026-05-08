---
title: DataProcessor
category: module
tags: [project/forum-reply-robot, tech/postgresql, system/persistence, system/html-parsing]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: DataProcessor 既是 PostgreSQL 持久化层，也是 HTML→纯文本+图片提取的清洗层，还负责把 LightRAG 的 KG/DC 三段拼成主 prompt。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# DataProcessor — 持久化 + 清洗 + prompt 拼装

文件：`src/ForumBot/data_processor.py`

它的职责实际上是三件事，捆在一个类里：

1. **PostgreSQL 持久化**：建表、UPSERT、token 累计、CSV 镜像。详见 [[数据库表结构]]。
2. **HTML 清洗 + 图片处理**：`extract_topic_data` 把 Discourse 返回的 `cooked` HTML 转纯文本，并替换 `<img>` 与 lightbox 链接，再交给 [[ImageProcessor]] 把图片→文字描述。
3. **prompt 拼装**：`format_search_results_for_prompt` 把 LightRAG 返回的三段 JSON 块 + 论坛搜索结果合并成最终 system prompt。

## HTML 清洗规则（`process_html_content_with_image_links`）

- `<img src=...>` → `[img: (<src>)]`
- `<a class="lightbox" href=...>` → `[img: (<href>)]`
- BeautifulSoup `get_text()` 抹除其他标签
- 多空行折叠：`re.sub(r'\n+', '\n', ...)`

之后 [[ImageProcessor]] 用正则 `\[img: \((.*?)\)\]` 找回这些占位，访问图片做多模态识别，把占位替换为 `[图片: <模型描述>]`；用户头像（URL 含 `user_avatar`）则直接删除。

## 预审就绪解析（`parse_pre_audit_readiness`）

预审帖通过表单嵌入 HTML 表格汇报"是否准备好AI预审"。函数尝试两种解析：

1. 找 `<tr>` → 第一格是字段名、第二格是值的表格行。
2. 全局正则 `字段名\s*[：:]*\s*(是|否)`，带负向先行断言避免吃到"是/否"占位文本。

支持去掉"（必选）"后缀做前缀匹配。

## 主 PROMPT_TEMPLATE

文件顶部的英文长 prompt（"---Role--- ... ---Goal--- ..."）要求：

- 严格只用提供的 Context（Knowledge Graph + Document Chunks）回答；
- 输出**中文 Markdown**；
- 不输出 mermaid/plantuml/graphviz 语法（避免 Discourse 渲染问题）；
- 维持"信息综合专家"角色，拒绝 persona 切换。

`format_search_results_for_prompt` 实现：

```
related_docs (字符串) → extract_json_blocks 拆出 3 段 ```json``` 块
  → 分别加上 -----Entities(KG)----- / -----Relationships(KG)----- / -----Document Chunks(DC)-----
  → 后追加 -----Search Result-----（来自论坛搜索）
  → 塞进 PROMPT_TEMPLATE.format(history='', context_data=...)
```

如果 LightRAG 返回的 chunks 不足 3 段，则降级为原始字符串。

## 与 token tracker 的关系

DataProcessor 自身**不**记录 token；它只是把 [[Token使用量追踪|`token_tracker`]] 暴露的 dict 落到 `consume_tokens_topic` 表。

## 用户

- [[ForumMonitor]]：主消费者，几乎所有方法都被它调用。
- [[ForumBot独立API]]：复用 `format_search_results_for_prompt`。
- [[SchemaValidation_预审流水线]]：复用 `extract_topic_data` + `parse_pre_audit_readiness`。
