---
title: Wiki索引
---

# Wiki索引

*此索引自动维护。最后更新：2026-05-08T10:50:00+08:00*

## 项目

- [[projects/forum-reply-robot/forum-reply-robot]] — 自动监控论坛新帖子并使用AI生成智能回复的机器人系统，集成LightRAG检索和Redfish Schema验证
- [[projects/discourse/discourse]] — Discourse开源论坛平台的Docker容器化部署项目，包含Jenkins CI/CD流水线和内容迁移工具

## 概念

### 论坛回复机器人

- [[concepts/lightrag-integration]] — LightRAG客户端集成，支持文档上传、删除、状态监控
- [[concepts/ai-processing-pipeline]] — 多阶段AI处理流程：摘要生成、提示词注入检测、答案验证
- [[concepts/forum-monitoring-architecture]] — 多线程监控系统，包含Flask健康检查和守护线程轮询
- [[concepts/redfish-schema-validation]] — Redfish API合规性验证流程
- [[concepts/token-tracking]] — 按话题聚合LLM API调用的token使用量

### Discourse论坛部署

- [[concepts/discourse-docker-deployment]] — Discourse论坛的Docker容器化部署框架
- [[concepts/discourse-jenkins-pipeline]] — Jenkins自动化构建Discourse镜像的流水线
- [[concepts/discourse-content-migration]] — 从昇腾社区批量迁移文章到Discourse论坛的工具

## 综合

- [[synthesis/论坛自动化-×-Docker部署]] — 两个论坛系统项目的架构对比
- [[synthesis/LightRAG-×-内容迁移]] — 内容处理的两个维度对比

## 实体

## 技能

## 参考资料

## 日志