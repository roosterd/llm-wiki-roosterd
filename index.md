---
title: 索引
updated: 2026-05-07T19:50:00+08:00
---

# Wiki 索引

知识库目录。源资料目录：`opensourceways/`，包含两个项目 [[forum-reply-robot]] 与 [[discourse]]。

## 项目

### [[forum-reply-robot]] — Discourse 论坛自动回复机器人

架构：

- [[数据流与处理流水线]] — 在线回复轴的端到端 11 步流水线
- [[数据库表结构]] — PostgreSQL 8 张表，分轨去重设计
- [[双轨摄入_RAG索引_搜索]] — LightRAG 离线索引 vs 论坛搜索 API 在线
- [[SchemaValidation_预审流水线]] — Redfish 评审帖独立检查管线

模块：

- [[ForumMonitor]] — 总编排器
- [[AIProcessor]] — 6 个 LLM 调用封装
- [[ForumClient_Discourse_API]] — Discourse + 检索的 HTTP 胶水
- [[DataProcessor]] — 持久化 + HTML 清洗 + prompt 拼装
- [[LightRAGClient]] — LightRAG 写入端运维
- [[IncrementUpdateTimer]] — 每日 02:00 增量同步
- [[ForumBot独立API]] — 同步问答 HTTP 服务

主题：

- [[提示词注入防御机制]] — 三道防线
- [[Token使用量追踪]] — 全局计数器 + DB 落库
- [[Docker容器加固]] — 非 root + 删编译器/dpkg + 启动后删配置

### [[discourse]] — Discourse 论坛部署 + Jenkins + 内容迁移

部署：

- [[Discourse部署架构]] — 多容器分布式（web_only + 外部 PG/Redis）
- [[discourse_config_镜像加固]] — 阶段 2 Dockerfile 的硬化清单
- [[Jenkins构建流水线]] — 9 参数注入 + sed 替换 + bootstrap
- [[discourse_docker]] — 上游 launcher + pups 模板工具

迁移：

- [[HiAscend内容迁移脚本]] — HiAscend → Discourse 的批量迁移工具

参考：

- [[discourse-main_上游镜像]] — 上游 main 分支源码快照（不直接运行）

## 概念 (concepts/)

- [[LangGPT结构化提示词模板]] — 八段式 system prompt 风格
- [[Pups模板系统]] — Discourse 的 YAML 配置 DSL（templates/env/run/hooks）

## 实体 (entities/)

- [[LightRAG]] — 知识图谱 + 文档切片的 RAG 服务
- [[GitCode]] — 中国大陆 Git 托管平台，REST API 与 GitHub v5 兼容
- [[Redfish]] — DMTF 制定的服务器/BMC 管理 API 规范
- [[Discourse论坛API]] — Discourse 的 REST/JSON API 约定

## 综合 (synthesis/)

- [[容器加固策略对比_两个项目]] — 两种"加固哲学"在同组织内并存（最小化凭据落盘 vs 最小化进程权限）
- [[Discourse_API_作为契约面]] — 三组代码同时调 Discourse 同一组端点，把它变成组织级 RPC 平台
- [[凭据注入模式_sed与启动后删除]] — 构建期烘焙 vs 运行时删除，对应不同威胁模型
- [[双进程容器架构_监控加定时器]] — 两个项目都把"在线服务+后台周期任务"塞同一容器，但管理方式截然不同

## 参考 (references/)

- [[wiki-lint-报告-2026-05-08]] — 37 页 / 46 源 / 0 断链 / 0 孤儿的质量快照
