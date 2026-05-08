---
title: Redfish Schema验证
category: concept
tags:
  - redfish
  - dmtf
  - schema验证
  - json-schema
  - 合规检查
summary: Redfish API合规性验证流程：相关性检测、评审点提取、URI生成、JSON Schema验证、规则合规检查。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/end_to_end_check.py
provenance:
  extracted: 0.75
  inferred: 0.25
  ambiguous: 0.0
---

# Redfish Schema验证

Redfish是DMTF定义的服务器管理REST API标准。本流程验证Redfish API实现是否符合JSON Schema定义和合规规则。

## 处理流程

```
帖子 → Redfish相关性判断 → 提取评审点 → 过滤Redfish评审点 →
生成URI示例 → Schema验证 → 规则合规性检查 → 最终报告
```

## 核心函数

### 帖子处理

```python
process_post(title, content, schema_dir, output_dir)
```

1. `is_post_redfish_related()` — 关键字检测
2. `extract_review_points()` — 解析HTML提取评审段落
3. `filter_redfish_review_points()` — 区分Redfish/非Redfish评审点
4. `check_single_review_point()` — 逐评审点验证
5. `generate_final_result()` — 生成Markdown总结

### 相关性检测

检查的关键字：
- 直接：`redfish`
- 相关：`bmc`, `ipmi`, `restful api`, `dmtf`, `@odata.id`, `@odata.type`

### 单评审点检查

```python
check_single_review_point(review_point, schema_dir, output_dir)
```

**阶段1：URI生成**
- LLM生成Redfish URI响应体示例
- 示例保存为JSON文件

**阶段2：Schema验证**
- `JSONSchemaValidator` 对DMTF schemas验证
- 统计：pass/warn/fail/skip

**阶段3：规则合规**
- 检查 `REDFISH_COMPLIANCE_RULES`
- 严重程度：must/should/may
- 返回合规率和失败详情

## 重试机制

API错误触发重试，带缓存：

```python
# 重试时缓存URI示例和检查结果
if error_phase != 'uri':
    cached_uri_sample = check_result['_uri_sample']
    cached_checks = {...}  # 跳过重新验证
```

最大重试次数：`Config.MAX_RETRY`，间隔：`Config.RETRY_DELAY`

## 结果格式

```markdown
# 帖子评审结论：{标题}
**帖子相关性**：与 Redfish 相关

- 总评审点数：N
- Redfish 相关评审点：M

## 总体结果：通过/不通过

### 评审点 1：{标题}
- URI 示例生成：通过/失败
- Schema 验证：详情
- 规则合规性检查：详情
```

## 论坛机器人入口

```python
run_schema_check(title, user_question, topic_id, config)
```

返回Markdown结果字符串，用于论坛发布。

## 相关

- [[projects/forum-reply-robot]]
- [[concepts/forum-monitoring-architecture]]
- [[concepts/json-schema-validation]]