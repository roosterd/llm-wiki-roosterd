---
title: Discourse论坛API
category: entity
type: api
tags: [tech/discourse, tech/rest]
sources:
  - opensourceways/discourse/discourse-main/README.md
  - opensourceways/discourse/discourse_config/containers/web_only.yml
  - opensourceways/discourse/discourse_config/migrate/hiascend_method.py
  - opensourceways/forum-reply-robot/src/ForumBot/forum_client.py
  - opensourceways/forum-reply-robot/src/ForumBot/data_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: Discourse 提供 JSON REST API，任何以 .json 结尾的 URL 都返回等价的 JSON；写操作需 Api-Key + Api-Username 头做管理员鉴权。
provenance:
  extracted: 0.7
  inferred: 0.3
  ambiguous: 0.0
---

# Discourse 论坛 API

Discourse 的 REST API 有个简单约定：在任何页面 URL 后加 `.json`，就能拿到该页面对应的 JSON 数据。^[inferred] 这是 Discourse 官方惯例，上游文档里多次提到。

## 本知识库内实际用到的端点

来自 [[forum-reply-robot]] 和 [[HiAscend内容迁移脚本]] 的实际调用：

| 端点 | 方法 | 调用者 | 用途 |
|---|---|---|---|
| `/latest.json?page=N` | GET | [[ForumClient_Discourse_API#fetch_all_forum_topics]] | 最新话题分页列表 |
| `<category_path>.json?page=N` | GET | 同上 | 按分类拉话题列表 |
| `/t/<id>.json` | GET | [[ForumClient_Discourse_API#fetch_topic_details]]，[[HiAscend内容迁移脚本#get_topic_content]] | 单帖详情，含 `post_stream.posts[].cooked` HTML |
| `POST /posts.json` | POST | [[ForumClient_Discourse_API#reply_to_topic]]，[[HiAscend内容迁移脚本#post]] | 发帖/回帖 |

## 鉴权

写操作需要：

```
Api-Key: <管理员 API key>
Api-Username: <以哪个用户身份发布>
Content-Type: application/json
```

Api-Key 是整个 Discourse 实例范围的；Api-Username 指定"以谁的身份发布"——只要 Api-Key 持有者有权限，就能代任何用户发布。这是 Discourse 的管理员 API 模式。

读操作通常不需要鉴权（除非话题在受限 category）。

## 话题对象的关键字段

基于 [[forum-reply-robot]] 的 `extract_topic_data` 与 HiAscend 迁移脚本的使用：

```json
{
  "id": 12345,
  "title": "...",
  "created_at": "2026-05-07T10:23:45.123Z",  // ISO8601 UTC 带 Z 后缀
  "bumped_at": "...",                         // 最后活跃时间，用于增量抓取
  "tags": [{"name": "..."}] | ["..."],        // 两种形态
  "pinned": false,
  "topic_accepted_answer": true/false,        // 话题层级：是否有被采纳答案
  "post_stream": {
    "posts": [
      {
        "cooked": "<html>...",                // 渲染后的 HTML（带 <img>/<a>）
        "post_url": "/t/.../12345/2",
        "accepted_answer": true/false,        // post 层级：是否是被采纳的那条回复
        "username": "author_name",
        "is_solution": ...                    // HiAscend 代码用到此键 ^[inferred]
      }
    ]
  }
}
```

## Post 发布响应

```json
{
  "topic_id": <new_id>,
  "topic_slug": "some-url-slug"
}
```

HiAscend 脚本用 `{base_url}/t/{slug}/{topic_id}` 拼 URL。

## 分类路径约定

URL 形如 `/c/<parent-slug>/<child-slug>/<id>`，对应的 JSON 在加 `.json` 后缀后可拿到。本仓内 [[forum-reply-robot]] 的 `monitor.category_path` 配置就是这种路径的数组，让机器人按多个分类并行拉取。

## 图片处理

帖子正文的 `cooked` HTML 里，图片有两种形态：

- `<img src="...">` — 直接嵌入
- `<a class="lightbox" href="...">` — 点击放大的 lightbox 包装

[[DataProcessor]] 的 `process_html_content_with_image_links` 把两者都转成 `[img: (<url>)]` 占位符，便于后续图片识别流水线（[[ImageProcessor]]）处理。

## 自建搜索（不是 Discourse 原生）

`forum-reply-robot` 的 `search_related_topics` 打到 `config.search.base_url + endpoint`——**这不是** Discourse 自带的 `/search.json`。这是 opensourceways 自己的搜索网关，可能基于 Elasticsearch 或相似工具。^[inferred] 返回 `records[]` 列表，每项带 `title / textContent / path`，其中 `path` 可能是 `/t/topic/<id>` 也可能是外站 URL 或文档站路径。

## 部署方（[[discourse]]）暴露这些端点

- [[Discourse部署架构]] 里 nginx 监听 8080（SSL），外部反代到标准 443。
- 没有直接暴露管理 API；开发者管理界面在 `/admin/...`。
- API key 的分发与生命周期管理在 [[discourse_config_镜像加固]] 里没有涉及——^[inferred] 这是在 Discourse UI（`/admin/api`）里手动管理的。

## 参考

- [Discourse API Docs](https://docs.discourse.org/)
- 本仓实现：[[ForumClient_Discourse_API]] · [[HiAscend内容迁移脚本]]
