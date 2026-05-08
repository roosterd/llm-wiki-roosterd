---
title: discourse
category: project
tags: [project/discourse, system/forum, tech/docker, tech/rails]
sources:
  - opensourceways/discourse/discourse_config/README.md
  - opensourceways/discourse/discourse_docker/README.md
  - opensourceways/discourse/discourse-main/README.md
  - opensourceways/discourse/discourse_config/Dockerfile
  - opensourceways/discourse/discourse_config/jenkins/build_local.sh
  - opensourceways/discourse/discourse_config/jenkins/discourse_build.sh
  - opensourceways/discourse/discourse_config/migrate/auto.py
  - opensourceways/discourse/discourse_config/migrate/hiascend_method.py
created: 2026-05-07
updated: 2026-05-07
summary: opensourceways 的 Discourse 部署配置仓——叠在官方 discourse_docker 之上做加固镜像构建（Jenkins）+ 内容迁移（HiAscend → Discourse）。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# discourse

这是 opensourceways 自建 Discourse 论坛实例的**部署仓**，三块互相独立的内容捆在一起：

| 子目录 | 角色 | 上游 |
|---|---|---|
| `discourse-main/` | 上游 [Discourse](https://github.com/discourse/discourse) main 分支的镜像/快照 | 官方仓 |
| `discourse_docker/` | 上游 [discourse/discourse_docker](https://github.com/discourse/discourse_docker) 的镜像 | 官方仓（pups + launcher） |
| `discourse_config/` | **opensourceways 自己的**部署配置：Jenkins 构建脚本 + 加固 Dockerfile + 内容迁移脚本 | 本组织自维护 |

阅读顺序应该是 `discourse_config/` 最重要——其他两个是 vendor 进来的依赖。

## 部署形态

[[Discourse部署架构]]：

- 多容器拆分：**web_only** 容器 + 外部 PostgreSQL + 外部 Redis（不用官方 standalone 模板）。
- 镜像构建：先用 [[discourse_docker]] `launcher bootstrap web_only` 产出 `local_discourse/web_only:latest` → 再用 [[discourse|discourse_config]] 的 `Dockerfile` 在其上做加固，产出最终生产镜像。
- 域名：`discourse.test.osinfra.cn`（测试环境，从 web_only.yml 的 `DISCOURSE_HOSTNAME` 推断）。

## CI/CD 形态

[[Jenkins构建流水线]]：

- `jenkins/discourse_build.sh` 是 Jenkins 入口脚本，9 个参数（workspace + 基础镜像 + maxmind + DB 用户/密码 + GitHub 用户/密码 + 开发者邮件 + redis 密码）。
- `jenkins/build_local.sh` 是开发者本地构建版（启用同容器内的 redis/postgres 模板做端到端测试）。

## 内容迁移工具

[[HiAscend内容迁移脚本]]：`discourse_config/migrate/` 下的两个 Python 脚本，从华为云 hiascend.com 论坛抓帖子，HTML 转 Markdown，按时间顺序归类到目标 category，再通过 Discourse `POST /posts.json` 重新发布。

注意：**这条迁移管线写到 `discuss.mindspore.cn`** —— 与本部署的 hostname `discourse.test.osinfra.cn` 不一致。^[ambiguous] 可能是历史脚本被归档进来，或迁移脚本服务于另一个 Discourse 实例。

## 与 [[forum-reply-robot]] 的关系

discourse 项目 = 论坛**本体**的部署。
forum-reply-robot 项目 = 论坛的**外部业务客户端**，通过 Discourse REST API 读写帖子。

它们之间的接口契约就是 Discourse 的 API：

| Discourse API | discourse 这边 | forum-reply-robot 这边 |
|---|---|---|
| `/latest.json`、`/c/<category>.json`、`/t/<id>.json` | 由部署提供 | [[ForumClient_Discourse_API#fetch_all_forum_topics]] 调用 |
| `POST /posts.json` | 由部署提供 + plugin 鉴权 | [[ForumClient_Discourse_API#reply_to_topic]] 用 Api-Key 调用 |
| 自建搜索网关 | 不在 discourse 仓内 ^[inferred] | [[ForumClient_Discourse_API#search_related_topics]] |

## 关键技术栈

- 应用：Ruby on Rails + Ember.js（discourse-main）
- 数据：PostgreSQL 16（discourse_config 显式升级 client）+ Redis 7
- 进程管理：runit（容器内 `/etc/service`），`unicorn_launcher` 起 unicorn
- 镜像基础：`discourse/base:2.0.20260209-1300`（discourse_config Jenkins 脚本里指定）
- 反向代理：内置 nginx（容器内）
- 插件：`docker_manager` + `discourse-easecheck` + `discourse-translator`

## 链接

- 部署：[[Discourse部署架构]] · [[discourse_config_镜像加固]] · [[Jenkins构建流水线]] · [[discourse_docker]]
- 迁移：[[HiAscend内容迁移脚本]]
- 上游参考：[[discourse-main_上游镜像]]
- 实体：[[Discourse论坛API]] · [[Pups模板系统]]
