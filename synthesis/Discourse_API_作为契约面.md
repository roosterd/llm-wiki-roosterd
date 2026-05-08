---
title: Discourse_API_作为契约面
category: synthesis
tags: [tech/discourse, system/integration, synthesis]
sources:
  - opensourceways/discourse/discourse-main/README.md
  - opensourceways/discourse/discourse_config/migrate/hiascend_method.py
  - opensourceways/forum-reply-robot/src/ForumBot/forum_client.py
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-08
updated: 2026-05-08
summary: 本仓内有三组代码同时调用 Discourse API 的同一组端点（list/details/post），它们对"管理员 API key"和"as-username 发布"的依赖把 Discourse 变成了组织内部的一个 RPC 平台。
provenance:
  extracted: 0.55
  inferred: 0.45
  ambiguous: 0.0
---

# Discourse API 作为契约面

把本仓内**所有**调 Discourse API 的代码并排看，能看出 Discourse 在 opensourceways 内不只是"论坛产品"，而是**一个准 RPC 平台**：

| 调用方 | 项目 | 调用模式 | 业务目的 |
|---|---|---|---|
| [[ForumClient_Discourse_API]].fetch_all_forum_topics | forum-reply-robot | 持续轮询 | 看新帖以触发 LLM 回答 |
| [[ForumClient_Discourse_API]].fetch_topic_details | forum-reply-robot | 按需触发 | 拿单帖详情做 NLP |
| [[ForumClient_Discourse_API]].reply_to_topic | forum-reply-robot | 按需触发 | 发 LLM 回答 |
| [[HiAscend内容迁移脚本]].post | discourse | 一次性批量 | 从外部论坛迁内容进来 |

它们都共享同一组 4 个端点：

```
GET  /latest.json | <category>.json | /t/<id>.json
POST /posts.json
```

且都用同一种鉴权方式：

```
Api-Key:      <某个管理员级 key>
Api-Username: <要"伪装成"的用户名>
```

这意味着 **Discourse 的 admin API 在 opensourceways 内被当作一个"代发布"接口**——不仅人类发帖，也允许机器人和迁移工具以任意用户身份发帖。

## 这种契约的特性

### 优点：低成本集成

任何想往论坛里写内容的工具，只需要拿到 Api-Key 就能立刻参与。HiAscend 迁移和 LLM 回答机器人是两个完全独立的项目，但二者都不需要改 Discourse 本身一行代码。

### 风险：Api-Key 是"组织级超级凭证"

`Api-Key + Api-Username=admin` 等于完整的论坛控制权。一旦泄漏后果严重：

- 改任何用户密码
- 删任何帖子
- 发钓鱼帖
- 拿 backups（Discourse 提供 backup API）

两个项目都没在仓内**安全地存放 Api-Key**：

- forum-reply-robot 的 `config.yaml` 里写 `api_key: '************************************'`（在源仓里是占位星号），实际 key 由部署方注入。[[Docker容器加固|启动后删 config]] 是补救。
- HiAscend 脚本的 `self.api_key = ""` 是空串，靠开发者运行时手填。

这两种"占位+运行时注入"的模式都依赖部署机器的访问控制。

### 风险：as-username 没有审计区分

Discourse 的帖子作者字段记录的是 `Api-Username` 指定的那个人，**不**额外记录"由 Api-Key 代发"。意味着：

- 论坛 UI 看不出"这是机器人发的"还是"用户自己发的"——除非帖子内容里写了"答案由AI生成"前缀（forum-reply-robot 这么做了）。
- HiAscend 迁移脚本随机选 4 个真人用户名（"Hanshize"等）发布老帖子——从论坛角度看就是这 4 个人发的。^[ambiguous] 这是否得到这 4 人同意，源码不体现。

这是**身份代发的可观测性盲区**。

## 与 [[forum-reply-robot]] 的特殊耦合

forum-reply-robot 不只是消费者，它还**额外依赖 Discourse 的两个非标准约定**：

1. `cooked` HTML 字段里的 `<a class="lightbox">` —— 这是 Discourse 自定义包装。
2. 表单帖里的 `<tr><td>字段名</td><td>值</td></tr>` 表格结构（[[DataProcessor#parse_pre_audit_readiness]] 解析"是否准备好AI预审"）。

这表示如果上游 Discourse 把 cooked 渲染规则改了，forum-reply-robot 会静默坏掉。^[inferred] 这是个**版本耦合点**——锁定 Discourse 的 [[discourse-main_上游镜像|`v2026.2.1`]] 是必要的，否则升级会引入回归。

## 自建搜索为何"不通过 Discourse API"

[[ForumClient_Discourse_API#search_related_topics]] 打到的不是 Discourse 自带的 `/search.json`，而是 `config.search.base_url`——一个自建网关。^[inferred] 可能的原因：

- Discourse 自带搜索是 PostgreSQL FULL TEXT，召回率不如 Elasticsearch。
- opensourceways 已经有跨多个论坛站的统一搜索（"OpenSearch"或类似），让多站共用一个索引。
- Discourse 的 search.json 有速率限制。

这意味着 **API 契约面其实是"读+写两个独立面"**：

- 读（搜索） → 自建网关
- 读（话题详情）+ 写（发帖） → Discourse 原生 API

## 启示

如果要把 opensourceways 内"所有调 Discourse 的工具"标准化，有几个可以做的事：

- **统一 SDK**：把 forum-reply-robot 的 [[ForumClient_Discourse_API]] 与 HiAscend 脚本的 ArticlePoster 合并成一个 Python 包。当前是两份独立实现，重叠 80%。
- **API key 网关**：让客户端用短期 token 而非常驻 Api-Key，由网关负责轮转 + 审计。
- **as-username 标识**：在 Discourse 端 patch，让代发的帖子在元数据上明确标注是由机器人发的。

这些都是当前架构的下一步迭代方向。

## 相关

- [[Discourse论坛API]] · [[ForumClient_Discourse_API]] · [[HiAscend内容迁移脚本]]
- [[forum-reply-robot]] · [[discourse]]
