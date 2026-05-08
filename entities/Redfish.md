---
title: Redfish
category: entity
type: standard
tags: [tech/redfish, tech/json-schema, tech/dmtf]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/end_to_end_check.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/extract_reviews.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/redfish_uri_generator.py
  - opensourceways/forum-reply-robot/Dockerfile
created: 2026-05-07
updated: 2026-05-07
summary: Redfish 是 DMTF 制定的服务器/BMC 管理 API 规范，基于 RESTful + JSON Schema；forum-reply-robot 的预审流水线对开发者贴出的"评审点"做规范一致性校验。
provenance:
  extracted: 0.7
  inferred: 0.3
  ambiguous: 0.0
---

# Redfish

[Redfish](https://www.dmtf.org/standards/redfish) 是 DMTF（Distributed Management Task Force）制定的服务器/BMC（Baseboard Management Controller）管理标准，基于：

- RESTful HTTP API
- JSON 数据格式
- **JSON Schema** 做静态约束（每个资源类型都有对应的 schema 文件）
- OData v4 元数据约定（`@odata.id`、`@odata.type`、`@odata.context`）

## 在本仓库内的体现

[[forum-reply-robot]] 项目下 `src/ForumBot/SchemaValidation/` 提供 [[SchemaValidation_预审流水线|Redfish 评审帖预审]]：

1. `extract_reviews.is_redfish_related` 用关键字（`redfish`、`bmc`、`ipmi`、`@odata.id` 等）粗筛与 Redfish 相关的内容。
2. `URIGenerator` 让 LLM 根据评审点描述生成一个**符合 Redfish 规范的 JSON 返回体**示例。重点要求：
   - 必须有 `@odata.context` / `@odata.id` / `@odata.type`（注意拼写）
   - 严格按照评审点内描述的属性类型生成示例值
3. `JSONSchemaValidator` 用 SchemaFiles 做静态 JSON Schema 校验。
4. `REDFISH_COMPLIANCE_RULES` 是一组 LLM 规则检查（must / should / may 三档严重度）。

## SchemaFiles 来源

不在仓库内，由 Dockerfile 在镜像构建时 clone：

```
https://gitcode.com/Richardli25/Redfish_SchemaFile.git
```

托管平台是 [[GitCode]]，仓主 `Richardli25`。运行时镜像里的 `.git/` 已被删，只剩 schema JSON 文件 ^[inferred] 这是 DMTF 官方 schema 的一份镜像或子集。

## 评审点结构

`extract_reviews.extract_review_points_from_html` 期望文档里有：

```
## 评审点 1：xxx
（评审点 1 的内容）
## 评审点 2：xxx
...
```

只接受 markdown `##/###` 标题或 HTML `<h3>/<h4>`，且必须明确写"评审点 N："，不接受纯数字编号 1/2/3。

## 关联术语

| 术语 | 含义 |
|---|---|
| BMC | Baseboard Management Controller（服务器底板管理控制器，物理服务器侧的"小电脑"） |
| IPMI | 老一代管理协议，Redfish 是其继承者 |
| @odata.id | OData 资源 URI |
| @odata.type | OData 资源类型，形如 `#GraphicsControllers.v1_0_0.GraphicsController` |
| odata.context | 元数据指针，告诉客户端 schema 在哪里 |

## openUBMC 关系

config 里 `gitcode.owner=openUBMC, repo=docs, base_path=docs/zh/development` 暗示本机器人服务的论坛是 [openUBMC](https://gitcode.com/openUBMC)（华为开源 BMC 项目）的开发者社区 ^[inferred] —— 所以 Redfish 评审在这个社区是高频话题，机器人专门为它做了一条独立流水线。

## 相关

- 模块：[[SchemaValidation_预审流水线]]
- 上游：[[GitCode]] 上的 Redfish_SchemaFile 仓
