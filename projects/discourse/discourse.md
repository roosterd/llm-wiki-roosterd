---
title: Discourse论坛部署
category: project
tags:
  - discourse
  - 论坛
  - docker
  - ruby-on-rails
  - ci-cd
summary: Discourse开源论坛平台的Docker容器化部署项目，包含多容器架构、Jenkins CI/CD流水线、插件集成和内容迁移工具。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/discourse
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# Discourse论坛部署

Discourse开源论坛平台的容器化部署和运维项目。

## 项目结构

```
discourse/
├── discourse_config/       # 自定义配置和构建脚本
│   ├── containers/         # 容器定义文件
│   ├── jenkins/            # Jenkins构建脚本
│   └── migrate/            # 内容迁移工具
├── discourse_docker/       # 官方Docker部署框架
│   ├── launcher            # 容器管理脚本
│   ├── templates/          # 容器模板
│   ├── samples/            # 示例配置
│   └── image/              # Docker镜像定义
└── discourse-main/         # Discourse主程序代码
```

## 核心组件

### [[concepts/discourse-docker-deployment]]

Docker容器化部署框架：
- 单容器模式（standalone）适合简单部署
- 多容器模式（web_only + data + redis）适合生产环境
- `launcher`脚本管理容器生命周期

### [[concepts/discourse-jenkins-pipeline]]

Jenkins CI/CD流水线：
- 自动化构建Discourse镜像
- 配置参数注入（数据库、Redis、插件）
- 版本控制：v2026.2.1

### [[concepts/discourse-content-migration]]

内容迁移工具：
- 从昇腾社区（hiascend.com）迁移文章
- HTML转Markdown转换
- 批量发布到目标论坛

## 插件集成

`web_only.yml`配置中安装的插件：

| 插件 | 来源 | 用途 |
|---|---|---|
| docker_manager | discourse官方 | Docker容器管理 |
| discourse-easecheck | opensourceways | 自定义功能 |
| discourse-translator | opensourceways | 翻译功能 |

## 部署架构

多容器分离架构：

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Web容器        │────▶│  PostgreSQL     │     │  Redis          │
│  (Nginx+Puma)   │     │  192.168.1.38   │     │  192.168.1.37   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

优势：
- 最小化升级停机时间
- 支持多服务器扩展
- 数据库独立部署提升性能

## 技术栈

| 层级 | 技术 |
|---|---|
| 应用框架 | Ruby on Rails |
| 前端框架 | Ember.js |
| Web服务器 | Nginx + Puma |
| 数据库 | PostgreSQL |
| 缓存 | Redis |
| 容器化 | Docker |
| CI/CD | Jenkins |

## 配置要点

### 环境变量

关键配置参数：
- `DISCOURSE_HOSTNAME`: 论坛域名
- `DISCOURSE_DB_HOST/USERNAME/PASSWORD`: 数据库连接
- `DISCOURSE_REDIS_HOST/PASSWORD`: Redis连接
- `DISCOURSE_DEVELOPER_EMAILS`: 管理员邮箱
- `UNICORN_WORKERS`: Web进程数

### SSL配置

自定义SSL证书配置：
- TLSv1.2 + TLSv1.3
- HTTP/2支持
- HSTS头强制HTTPS

### 代理配置

外部API代理：
- `/api-dsapi/` → `https://dsapi.osinfra.cn/`
- `/api-dsapi-test/` → `https://dsapi.test.osinfra.cn/`

## 相关概念

- [[concepts/discourse-docker-deployment]]
- [[concepts/discourse-jenkins-pipeline]]
- [[concepts/discourse-content-migration]]
- [[projects/forum-reply-robot]] — 相关论坛机器人项目
- [[synthesis/论坛自动化-×-Docker部署]] — 与forum-reply-robot项目的架构对比