---
title: 热点缓存
updated: 2026-05-08T10:50:00+08:00
---

# 热点缓存

*最近活动的语义快照。每次主要写入操作后更新。*

## 最近活动

- [2026-05-08T10:50:00+08:00] SYNTHESIZE — 创建2个综合页面：论坛自动化×Docker部署、LightRAG×内容迁移，发现8个候选综合机会
- [2026-05-08T10:46:23+08:00] CROSS_LINK — 修正forum-reply-robot项目的4个wikilink路径，统一使用[[path|display]]格式

## 活跃主题

- **论坛系统架构对比** — forum-reply-robot(AI回复)与discourse(Docker部署)的互补关系
- **内容生命周期** — LightRAG(入库检索)与内容迁移(出库发布)的方向对比
- **自动化管道** — AI处理流程与Jenkins CI/CD的相似模式

## 关键要点

- 两个论坛项目技术栈不同(Python vs Ruby)，但可互补：discourse提供平台，forum-reply-robot提供AI能力
- LightRAG和内容迁移工具处于内容生命周期不同端点，可串联为完整流程
- 两个项目都采用管道感知机制：LightRAG等待索引空闲，迁移工具控制批量间隔

## 开放问题

- forum-reply-robot能否容器化后作为discourse插件运行？
- 迁移后的Markdown能否直接作为LightRAG输入？
- 是否存在统一的内容生命周期管理框架？

## 待解决矛盾

*暂无*