---
title: discourse-main_上游镜像
category: reference
tags: [project/discourse, tech/rails, tech/ember, tech/ruby]
sources:
  - opensourceways/discourse/discourse-main/README.md
  - opensourceways/discourse/discourse-main/package.json
  - opensourceways/discourse/discourse-main/Gemfile
  - opensourceways/discourse/discourse-main/AGENTS.md
  - opensourceways/discourse/discourse-main/CLAUDE.md
  - opensourceways/discourse/discourse-main/AI-AGENTS.md
created: 2026-05-07
updated: 2026-05-07
summary: discourse-main/ 是上游 discourse/discourse main 分支的源码快照——Rails 8 + Ember.js + Postgres + Redis；opensourceways 通过 pups 模板指定 version 决定实际拉取的 tag，本仓内的源码只是参考镜像。
provenance:
  extracted: 0.7
  inferred: 0.3
  ambiguous: 0.0
---

# discourse-main（上游源码镜像）

`opensourceways/discourse/discourse-main/` 是上游 [discourse/discourse](https://github.com/discourse/discourse) 仓的镜像快照，**不是**opensourceways 运行时直接用的代码。

## 为什么仓里有这份镜像

实际生产镜像来自 pups 在 bootstrap 阶段的 `git clone discourse/discourse` + checkout `params.version`（当前 web_only.yml 里是 `v2026.2.1`）。所以：

- 这份镜像可能**只是作为离线参考**（比如 CI 无法访问 GitHub 时的备份）。^[inferred]
- 或者是做定制 patch 的起点，在这里改了再 rsync 进构建镜像。^[ambiguous] 没有 README 或脚本说明。

## 技术栈

从 `package.json` 和 `Gemfile` / README 可提取：

- **后端**：Ruby 3.4+ on Rails
- **前端**：Ember.js（主要），在迁移到更现代的工具链（有 `eslint.config.mjs` / `tsconfig.json` / `pnpm-workspace.yaml`）
- **DB**：PostgreSQL 13+
- **缓存**：Redis 7
- **前端构建**：pnpm + ember-cli
- **测试**：rspec + qunit
- **linting/format**：rubocop + prettier + stylelint + template-lint

## 顶层结构

```
discourse-main/
├── app/         # Rails MVC
├── config/      # Rails 配置（environments、routes、initializers）
├── db/          # 数据库 migration + seeds
├── lib/         # discourse_ip_info.rb 等（discourse_config Dockerfile 打了 IP 补丁的就在这）
├── public/      # 静态资源
├── frontend/    # 新的前端工作区（见 pnpm-workspace.yaml）
├── plugins/     # 官方+核心插件（bootstrap 阶段还会额外 clone docker_manager、discourse-easecheck、discourse-translator）
├── themes/      # 主题（Ember 组件 + scss）
├── migrations/  # 这是"从其他论坛迁移到 Discourse"的框架，不是 Rails 的 db/migrate
├── spec/        # rspec 测试（后端）
├── test/        # qunit 测试（前端）
├── script/      # rake 任务包装器（discourse_config/rails、discourse_config/discourse 调用它们）
├── bin/         # rails/ember-cli/system_rspec 可执行
└── docs/        # INSTALL 等文档
```

## 发行分支 vs tests-passed

上游 Discourse 有几条分支：

- `main` — 开发中（波动）
- `tests-passed` — 已通过测试的提交（pups 的 `version: tests-passed` 拉这个）
- `stable` — 定期从 tests-passed 开出的稳定版
- `vXXXX.Y.Z` — 发行 tag

opensourceways 生产用 `v2026.2.1`（从 web_only.yml 的 `params.version`）—— 明确锁定在版本而不是追 tests-passed ^[inferred] 这是稳定性优先的选择。

## 仓内的 AI/Agent 文档

- `AGENTS.md` — 上游社区对 coding agent 的建议
- `AI-AGENTS.md` / `CLAUDE.md` / `GEMINI.md` — Claude Code、Gemini 等工具各自的 CLAUDE.md 等价物

这些与本 wiki 摄入任务无关，但说明上游在 2026 年已经常态化与 AI 编码助手协作。

## opensourceways 对 discourse-main 的打补丁方式

**不在这里改**，而是在 [[discourse_config_镜像加固|discourse_config/Dockerfile]] 构建镜像时用 sed 修补：

```dockerfile
RUN sed -i "/def get(ip)/a \\    return nil if ip == '0.0.0.0'  # ignore all-zero IP" \
    /var/www/discourse/lib/discourse_ip_info.rb
```

这是一种"打包时 patch"策略，把补丁集中在 Dockerfile 里，避免 fork 上游仓。

## 与 [[forum-reply-robot]] 的接口

forum-reply-robot 是 discourse-main 暴露的 REST API 的**黑盒消费者**。discourse-main 对它来说只有：

- 话题列表：`/latest.json`、`/c/<category>.json`
- 话题详情：`/t/<id>.json` 的 `post_stream.posts[].cooked`（HTML）
- 发帖：`POST /posts.json`

详见 [[Discourse论坛API]]。

## 参考

- [Discourse 官方开发者文档](https://meta.discourse.org/c/documentation/developer-guides/56)
- [[Pups模板系统]] · [[discourse_docker]] · [[discourse_config_镜像加固]]
