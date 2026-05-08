---
title: GitCode
category: entity
type: platform
tags: [tech/git, tech/code-hosting]
sources:
  - opensourceways/forum-reply-robot/src/update_lightrag/gitcode_client.py
  - opensourceways/forum-reply-robot/src/update_lightrag/gitode_full_fetcher.py
  - opensourceways/forum-reply-robot/src/update_lightrag/gitcode_api_increment_fetcher.py
  - opensourceways/forum-reply-robot/Dockerfile
created: 2026-05-07
updated: 2026-05-07
summary: GitCode 是中国大陆的 Git 托管平台 (api.gitcode.com)，提供与 GitHub v5 类似的 REST API；forum-reply-robot 用它同步 openUBMC/docs 文档仓和 Redfish_SchemaFile 仓。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# GitCode

GitCode 是 [opensourceways](https://www.opensourceways.org/) 系下的 Git 托管平台（域名 `gitcode.com`，REST API 在 `api.gitcode.com/api/v5`）。在本知识库内由 [[forum-reply-robot]] 直接消费。

## 在 forum-reply-robot 中的两种用法

### 1. Dockerfile 镜像构建期 clone

```dockerfile
RUN git clone https://gitcode.com/Richardli25/Redfish_SchemaFile.git \
    /app/src/ForumBot/SchemaValidation/SchemaFiles && \
    rm -rf /app/.../SchemaFiles/.git
```

把 [[Redfish]] JSON Schema 文件作为构建时依赖打进镜像，运行时只读使用。详见 [[Docker容器加固]]。

### 2. 运行期文档同步 — `openUBMC/docs`

config: `gitcode.owner=openUBMC, repo=docs, base_path=docs/zh/development`。两条路径：

| 模式 | 类 | 实现方式 |
|---|---|---|
| 全量初始化 | `GitCodeFullFetcher` | **GitPython** + `git clone --depth 1 main` 然后本地遍历 markdown |
| 增量更新 | `GitCodeAPIIncrementFetcher` | **GitCode REST API** `/repos/{owner}/{repo}/commits?since=...` + `/compare/{base}...{head}` |

用 REST API 做增量是为了避免重复 clone 整个仓——只关心"自上次同步以来变更的 .md 文件"。

## API 形态

`gitcode_client.py` 表明 GitCode REST API 与 GitHub v5 兼容度高：

```
GET /repos/{owner}/{repo}/contents/{path}?ref=main      → 单文件，可能 base64 编码
GET /repos/{owner}/{repo}/commits?since={iso8601}&page= → 分页提交历史
GET /repos/{owner}/{repo}/compare/{base}...{head}       → 两个 commit 间的 files 差异
```

鉴权：`Authorization: Bearer <token>` **同时也设置** `PRIVATE-TOKEN: <token>` ^[inferred] 兼容两种鉴权风格。

`compare` 接口偶尔返回 429，本项目实现里有 30 秒等待重试，最多 2 次。

## 与 GitHub 的差异（推断）

- 时间格式：commits since 必须是 `Z` 后缀，本项目代码会把 `+00:00` 转成 `Z`。
- 文件状态值：见到的 status 包括 `deleted`、`removed`（GitHub 通常只用 `removed`），项目把两者都视为删除。

## 在另一个项目（discourse）里的关系

discourse 项目镜像在 `opensourceways/discourse/discourse-main/` —— 它是 discourse 上游 main 分支的镜像源，托管在 GitHub 而非 GitCode。但 [[discourse|opensourceways 自定义的 discourse_config]] 仓与 Jenkins 流水线是 opensourceways 自己维护的，运行在 GitCode 生态内 ^[inferred]。
