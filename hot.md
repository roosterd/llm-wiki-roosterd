---
title: Hot Cache
updated: 2026-05-07T19:50:00+08:00
---

## Recent Activity

- 摄入 [[discourse]]：16 个源文件 → 8 个 wiki 页（项目根 + 4 部署 + 1 迁移 + 1 引用 + 实体/概念跨项目共享）。
- 摄入 [[forum-reply-robot]]：30 个源文件 → 16 个 wiki 页。
- vault 初始化（首次构建 manifest/index/log/hot）。

## Active Threads

- 接下来：跑 cross-linker（找漏掉的 wikilink），跑 wiki-synthesize（找跨项目综合），跑 wiki-lint（质量报告）。

## Key Takeaways

- 两个项目通过 [[Discourse论坛API]] 形成清晰的客户端-服务端关系：[[discourse]] 部署论坛本体；[[forum-reply-robot]] 是其外部 API 客户端。
- 都做了"安全加固容器"，但策略侧重不同：[[discourse_config_镜像加固]] 强调"内部用户最小权限 + 删危险工具"；[[Docker容器加固]]（forum-reply-robot）强调"敏感凭据不落盘"。
- 都用"sed 替换 yml/config 占位"的凭据注入方式（[[Jenkins构建流水线]] 与 forum-reply-robot 启动后删 config）。
- forum-reply-robot 是个**双轴系统**：在线回复轴（[[ForumMonitor]] → [[AIProcessor]]）+ 离线索引轴（[[IncrementUpdateTimer]] → [[LightRAGClient]] → [[LightRAG]]）。
- forum-reply-robot 还有**第二条业务流水线** [[SchemaValidation_预审流水线]]，专门处理 [[Redfish]] 评审帖。
- 两个项目里都有**HiAscend → mindspore.cn**、**openUBMC discuss** 等多个 Discourse 实例的痕迹 ^[ambiguous] —— opensourceways 维护多个论坛站点，本仓内的脚本/配置可能服务于不同实例。

## Flagged Contradictions

- forum-reply-robot：`_generate_related_links` 在源码里完整实现但**未在主流水线被调用**（[[ForumMonitor]]）。
- forum-reply-robot：`consume_tokens_topic` 表用 `ON CONFLICT (topic_id) DO UPDATE` 但 DDL 里 topic_id **没有 UNIQUE 约束**（[[数据库表结构]]）。
- forum-reply-robot：`is_pipeline_status_busy` 在函数内 `api_key = None` 覆盖入参（[[LightRAGClient]]）。
- discourse：[[HiAscend内容迁移脚本]] 的 `base_url = "https://discuss.mindspore.cn"` 与 [[Discourse部署架构]] 的 `discourse.test.osinfra.cn` 不一致 — 可能是历史归档脚本。
- discourse：[[Jenkins构建流水线]] `discourse_build.sh` 第一行注释说明的参数列表与函数签名不符（注释里 8 个，签名 9 个）。
- discourse：`web_only.yml` 里 `web.ssl.template.yml` 既被启用又被注释提及（[[Pups模板系统]]）。
