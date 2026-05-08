---
title: Discourse Docker部署
category: concept
tags:
  - docker
  - discourse
  - 容器化
  - 多容器架构
summary: Discourse论坛的Docker容器化部署框架，支持单容器和多容器架构，通过launcher脚本管理容器生命周期。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/discourse/discourse_docker
provenance:
  extracted: 0.90
  inferred: 0.10
  ambiguous: 0.0
---

# Discourse Docker部署

Discourse官方提供的Docker容器化部署框架。

## 部署模式

### 单容器模式（standalone）

所有组件打包在一个容器中：
- Web服务器（Nginx + Puma）
- PostgreSQL数据库
- Redis缓存
- 适合：小型部署、开发测试

### 多容器模式（web_only + data）

组件分离部署：

| 容器 | 内容 | 优势 |
|---|---|---|
| web_only | Nginx + Puma + 应用代码 | 可扩展、快速切换 |
| data | PostgreSQL + Redis | 独立维护、数据安全 |

适合：生产环境、高可用、多服务器扩展

## Launcher脚本

容器管理命令行工具：

```bash
./launcher COMMAND CONFIG [--skip-prereqs] [--docker-args STRING]
```

| 命令 | 功能 |
|---|---|
| `bootstrap` | 根据配置初始化容器 |
| `start` | 启动容器 |
| `stop` | 停止容器 |
| `restart` | 重启容器 |
| `rebuild` | 销毁旧容器、重建、启动新容器 |
| `destroy` | 停止并删除容器 |
| `enter` | 进入容器shell |
| `logs` | 查看容器日志 |
| `cleanup` | 清理停止超过24小时的容器 |

## 目录结构

| 目录 | 用途 |
|---|---|
| `/containers` | 容器定义文件（用户管理） |
| `/samples` | 示例配置模板 |
| `/templates` | pups模板文件 |
| `/shared` | 共享卷（日志、上传文件） |
| `/cids` | 运行容器ID记录 |
| `/image` | Docker镜像定义 |

## 容器配置

### 模板组合

```yaml
templates:
  - 'templates/web.template.yml'
  - 'templates/postgres.template.yml'
  - 'templates/redis.template.yml'
  - 'templates/web.ssl.template.yml'
```

模板组合实现灵活配置。

### 端口暴露

```yaml
expose:
  - '80:80'   # HTTP
  - '443:443' # HTTPS
  - '2222:22' # SSH
```

### 卷挂载

```yaml
volumes:
  - volume:
      host: /var/discourse/shared
      guest: /shared
```

将持久化数据放在宿主机，便于容器重建。

### 环境变量

```yaml
env:
  DISCOURSE_DB_HOST: some-host
  DISCOURSE_DB_NAME: '{{config}}_discourse'
  UNICORN_WORKERS: 4
```

## 升级策略

1. **前端升级**: 通过 `/admin/upgrade` 页面
2. **重建升级**: `./launcher rebuild my_image`

多容器架构下可先构建新Web容器，再切换，最小化停机时间。

## 安全注意事项

多容器部署需配置防火墙：
- PostgreSQL端口限制访问
- Redis端口限制访问
- 使用ufw或iptables-persistent管理规则

## 相关

- [[projects/discourse]]
- [[concepts/discourse-jenkins-pipeline]]
- [[concepts/docker-container-management]]