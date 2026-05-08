---
title: forum-reply-robot
category: project
tags: [project/forum-reply-robot, system/automation, system/rag, system/llm-pipeline, lang/python]
sources:
  - opensourceways/forum-reply-robot/README.md
  - opensourceways/forum-reply-robot/main.py
  - opensourceways/forum-reply-robot/Dockerfile
  - opensourceways/forum-reply-robot/requirements.txt
  - opensourceways/forum-reply-robot/config/config.yaml
created: 2026-05-07
updated: 2026-05-07
summary: 论坛自动回复机器人，监控 Discourse 新帖、用 LLM + LightRAG 检索生成答案、回帖入库；同时支持基于 Redfish JSON Schema 的预审流水线。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# forum-reply-robot

一个面向 [[Discourse论坛API|Discourse]] 论坛的自动问答机器人。它由两条轴构成：

- **回复轴**（同步在线）：拉取新帖 → 防注入校验 → 摘要 → 检索（[[LightRAG]] + 论坛搜索 API）→ 大模型生成回答 → 相关性/质量过滤 → 回帖。
- **数据轴**（离线定时）：每日定时把论坛历史帖与 [[GitCode]] 文档仓 `openUBMC/docs` 增量同步进 LightRAG 索引。

此外内置一条 **Redfish 预审分支** ([[SchemaValidation_预审流水线]])：识别带"AI预审"标签且自助勾选"准备好"的帖子，对其评审点做 JSON Schema 校验 + LLM 合规规则检查，把 Markdown 报告回帖。

## 顶层结构

| 路径 | 角色 |
|---|---|
| `main.py` | Flask 入口，挂载 [[ForumMonitor]] 后台线程、[[IncrementUpdateTimer|LightRAG 增量定时器]]、`/health` 健康检查 |
| `src/ForumBot/` | 在线回复轴：监控、AI 调用、Discourse API、数据持久化 |
| `src/ForumBot/SchemaValidation/` | Redfish 预审子流水线（独立子模块） |
| `src/update_lightrag/` | 离线数据轴：[[LightRAGClient|LightRAG]] 文档同步、[[GitCode]] 文档抓取、定时器 |
| `config/config.yaml` | 集中配置（API key、各 base_url、阈值、定时器） |
| `Dockerfile` | 见 [[Docker容器加固]] |

## 关键架构点

- **数据库**：[[数据库表结构|PostgreSQL 8 张表]]，覆盖原始帖、已处理帖、预审帖、搜索/检索结果、token 用量。
- **LLM 多模型回退**：[[AIProcessor]] 维护 `model_list` 主备模型列表，调用失败时按顺序回退（注入检测、答案质量检查、图片识别都用同一套机制）。
- **多模态图片增强**：用户问题中的图片（`<img>` 与 lightbox `<a>`）被替换为 `[图片: <模型描述>]` 文本，再交给主模型 ^[inferred]这是把 RAG 上游的"非文本噪声"消化为文本的一种朴素做法。
- **CSV 镜像 + Git 同步**：处理结果除入库外还落 CSV，并通过 [[ForumMonitor#CSV-同步到-Git-仓库|`_sync_csv_to_git_repo`]] 推到一个外部 Git 仓库（当前代码里被注释，但保留实现）。
- **分轨防呆**：`forum_topics` 表记录"看到过的帖"，`processed_forum_topics` 记录"处理过的帖"；预审有自己一组 `pre_audit_topics` / `pre_audit_processed_topics`。

## 入口模式

| 模式 | 命令 | 行为 |
|---|---|---|
| 监控 + 健康检查（默认） | `python main.py` | 启动 Flask（端口 5000，绑定本机私网 IP）+ 后台线程跑 `ForumMonitor.start()` 循环 + 后台线程跑 LightRAG 增量定时器（每日 18:00 UTC，对应东八区凌晨 02:00） |
| 独立同步问答 API | `python -m src.ForumBot.api_main --port 5085` | 不监控论坛，仅暴露 `POST /process_question`，给单条问题做摘要+搜索+大模型回答（[[ForumBot独立API]]） |

## 配置敏感面

`config/config.yaml` 在容器内会在启动后被 `src/utils.py:delete_config_file` **物理删除**，把 API key 留在内存里；这是一种轻量"敏感信息防落盘"措施 ^[inferred]但它无法对抗内存读取或日志泄漏。

## 相关链接

- 子项目大纲：[[数据流与处理流水线]] · [[数据库表结构]] · [[双轨摄入_RAG索引_搜索]]
- 模块：[[ForumMonitor]] · [[AIProcessor]] · [[ForumClient_Discourse_API]] · [[DataProcessor]] · [[LightRAGClient]] · [[IncrementUpdateTimer]] · [[SchemaValidation_预审流水线]]
- 主题：[[提示词注入防御机制]] · [[Token使用量追踪]] · [[Docker容器加固]]
- 跨项目：与 [[discourse]] 项目的边界——本项目是"论坛 API 的客户端"，不部署论坛本体。
