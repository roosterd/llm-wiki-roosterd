---
title: Discourse部署架构
category: architecture
tags: [project/discourse, system/forum, tech/docker]
sources:
  - opensourceways/discourse/discourse_config/Dockerfile
  - opensourceways/discourse/discourse_config/containers/web_only.yml
  - opensourceways/discourse/discourse_config/jenkins/discourse_build.sh
  - opensourceways/discourse/discourse_config/templates/web.ssl.template.yml
  - opensourceways/discourse/discourse_docker/launcher
  - opensourceways/discourse/discourse_docker/samples/web_only.yml
created: 2026-05-07
updated: 2026-05-07
summary: opensourceways 的 Discourse 走多容器拆分——web_only 容器跑 Rails+nginx，PostgreSQL/Redis 在另外的主机；镜像分两阶段构建（pups bootstrap → 自定义 Dockerfile 加固）。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# Discourse 部署架构

opensourceways 不用官方推荐的 **standalone** 模板（一个容器塞下 Rails+pg+redis），而是采用 [discourse_docker README](https://github.com/discourse/discourse_docker) 提倡的"多容器分布式"形态。

## 拓扑

```
┌─────────────────────────────────────────────────┐
│  内部网段 192.168.1.0/24                         │
│                                                 │
│   ┌──────────────────────┐                      │
│   │ web_only container   │                      │
│   │  - Rails (unicorn)   │                      │
│   │  - sidekiq           │                      │
│   │  - nginx             │                      │
│   │  - runit (PID 1)     │                      │
│   │                      │                      │
│   │  hostname: discourse.test.osinfra.cn        │
│   │  内部端口: 8080 (HTTPS)                     │
│   └──────┬──────────────┘                       │
│          │                                      │
│          ├─ DB_HOST: 192.168.1.38 (PostgreSQL 16)
│          └─ REDIS_HOST: 192.168.1.37 (Redis 7)  │
└─────────────────────────────────────────────────┘
                  │
                  ▼
        外部反向代理 / 负载均衡 ^[inferred]
```

## 镜像两阶段构建

构建链：

```
[1] launcher bootstrap web_only
       ↓ 产出
    local_discourse/web_only:latest
    （基于 discourse/base:2.0.20260209-1300，由 pups + web_only.yml 配置）
       ↓
[2] FROM local_discourse/web_only:latest 的自定义 Dockerfile (discourse_config/Dockerfile)
       ↓ 加固后产出
    生产镜像（带 swr.cn-north-4 推送可能性 ^[inferred]）
```

阶段 1 由上游 [[discourse_docker]] 的 `launcher bootstrap` 完成，配置文件来自 [[discourse_config_镜像加固#web_only.yml|discourse_config/containers/web_only.yml]]：

- 启用三个 pups 模板：`web.template.yml` + `web.ratelimited.template.yml` + `web.ssl.template.yml`（**不**启用 redis/postgres 模板）。
- 启用 SSL（自定义 cert：`/etc/nginx/certs/discourse.crt` 而非 standalone 默认的 `/shared/ssl/`）。
- 监听 8080 而非 443（^[inferred] 上游有反代统一终结 TLS）。

阶段 2 由 [[discourse_config_镜像加固]] 的 Dockerfile 收紧权限、删 sudo、删编译/调试工具、切换非 root 用户 `discourse`。

## 启动入口

容器内进程树：

```
PID 1: runit (/etc/runit/...)
   ├─ /etc/runit/1.d/00-ensure-links   一次性建符号链接
   └─ /etc/service/unicorn/run         启动 unicorn (Rails)
       ├─ rake db:migrate（如果 MIGRATE_ON_BOOT=1）
       ├─ rake assets:precompile（如果 PRECOMPILE_ON_BOOT=1）
       └─ unicorn_launcher -E production -c config/unicorn.conf.rb
```

`/etc/service/cron`、`/etc/service/rsyslog` 在阶段 2 Dockerfile 里被显式删掉——非 root 用户跑不了 `seteuid`，所以这些服务被禁用。

## 反向代理与上游 API 集成

`web_only.yml` 的 `run:` 段在 nginx 配置中加了两个 location：

```
/api-dsapi/      → https://dsapi.osinfra.cn/        (生产环境 dsapi)
/api-dsapi-test/ → https://dsapi.test.osinfra.cn/   (测试环境 dsapi)
```

^[inferred] dsapi 应该是 opensourceways 的某个外部业务 API（"data service api"？），通过 nginx 把它代理到论坛同源下。

## SSL 配置差异

`discourse_config/templates/web.ssl.template.yml` 是上游 ssl 模板的精简版（去掉了对 IPv6 自动检测的小段），但 `web_only.yml` 实际启用的是 `templates/web.ssl.template.yml` 路径——指向 launcher 工作目录里的 templates。^[ambiguous] discourse_config 里这份文件是为了覆盖上游模板还是只是历史归档，没有 README 说明。

## 端到端密码与凭据流

Jenkins 把 9 个敏感参数注入 `web_only.yml`（[[Jenkins构建流水线]]）：

- `DISCOURSE_DB_USERNAME` / `DISCOURSE_DB_PASSWORD`
- `DISCOURSE_REDIS_PASSWORD`
- `DISCOURSE_MAXMIND_LICENSE_KEY`
- `DISCOURSE_DEVELOPER_EMAILS`
- GIT_USERNAME / GIT_PASSWORD（用于 `after_code` hook 中 clone 私有 plugin `discourse-easecheck`）

然后 `launcher bootstrap web_only` 把这些值烘焙进容器（pups 在 bootstrap 时把 yml 里的环境变量写进容器 `/var/www/discourse/...`）。生产镜像启动后从环境变量读取。

## 与 [[forum-reply-robot]] 的网络位置

forum-reply-robot 是另一个容器（自己的 [[Docker容器加固|Dockerfile]]），通过 HTTP 调 Discourse 的 `/posts.json` 等接口。它**不需要在同一台机器**——配置里写的是 hostname，意味着可以是跨主机部署。

## 参考

- [[discourse_docker]] · [[discourse_config_镜像加固]] · [[Pups模板系统]] · [[Jenkins构建流水线]]
