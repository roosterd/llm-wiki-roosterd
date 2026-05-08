---
title: 论坛回复机器人
category: project
tags:
  - 自动化
  - ai-agent
  - 论坛
  - rag
summary: 自动监控论坛新帖子并使用AI生成智能回复的机器人系统，集成LightRAG检索增强生成和Redfish Schema验证。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# 论坛回复机器人

一个自动监控论坛新帖子并智能回复的机器人系统。

## 系统架构

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  论坛监控器     │────▶│  AI处理器        │────▶│  论坛客户端     │
│  (监控线程)     │     │  (LLM调用)       │     │  (API发布)      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ LightRAG定时器  │     │ Schema验证器     │     │  数据存储       │
│  (增量更新)     │     │ (Redfish检查)    │     │  (PostgreSQL)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

## 核心组件

### [[concepts/lightrag-integration|LightRAG集成]]

检索增强生成系统，用于文档索引和语义搜索：
- 全量数据初始化
- 定时增量更新
- 文档上传/删除API

### [[concepts/ai-processing-pipeline|AI处理流程]]

多阶段AI处理流程：
- 问题摘要生成（≤100字符）
- 提示词注入检测（随机字符串封装）
- 答案相关性检查
- 答案质量验证

### [[concepts/forum-monitoring-architecture|论坛监控架构]]

多线程监控系统：
- 守护线程持续轮询
- 预审帖子检测（Redfish验证）
- 可配置检查间隔
- 健康检查端点（`/health`、`/health/detail`）

### [[concepts/redfish-schema-validation|Redfish Schema验证]]

Redfish API合规性验证流程：
- 从HTML帖子提取评审点
- LLM生成URI示例
- JSON Schema验证
- 规则合规性检查

## 技术栈

| 类别 | 库 |
|---|---|
| Web框架 | Flask 3.1.3 |
| AI/LLM | OpenAI SDK, LangChain, Qwen模型（SiliconFlow API） |
| 数据库 | PostgreSQL (psycopg2-binary) |
| 检索系统 | LightRAG客户端 |
| 定时调度 | schedule 1.2.0 |

## 部署

```bash
pip install -r requirements.txt
python main.py
```

服务绑定私有IP地址的5000端口。启动前需确保SchemaFiles目录已正确拉取。

## 安全特性

- 提示词注入检测，使用随机字符串封装用户输入 `^[inferred]`
- SSL验证可按端点配置
- 配置文件加载后自动删除（防止敏感数据落盘）
- API密钥封装在请求头中

## 相关概念

- [[concepts/lightrag-integration]]
- [[concepts/ai-processing-pipeline]]
- [[concepts/forum-monitoring-architecture]]
- [[concepts/redfish-schema-validation]]
- [[concepts/token-tracking]]
- [[synthesis/论坛自动化-×-Docker部署]] — 与discourse项目的架构对比