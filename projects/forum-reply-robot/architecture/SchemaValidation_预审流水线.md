---
title: SchemaValidation_预审流水线
category: architecture
tags: [project/forum-reply-robot, system/llm-pipeline, tech/redfish, tech/json-schema]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/end_to_end_check.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/redfish_review_workflow.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/redfish_common.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/redfish_uri_generator.py
  - opensourceways/forum-reply-robot/src/ForumBot/SchemaValidation/extract_reviews.py
  - opensourceways/forum-reply-robot/src/ForumBot/monitor.py
  - opensourceways/forum-reply-robot/Dockerfile
created: 2026-05-07
updated: 2026-05-07
summary: forum-reply-robot 的 Redfish 预审分支——识别带"AI预审"标签的帖子，对每个评审点做 LLM 生成 URI 示例 + JSON Schema 静态校验 + 合规规则检查，把 Markdown 报告回帖。
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# SchemaValidation 预审流水线

这是与标准回复轴**并列**的第二条业务线，专门处理 [[Redfish]] 评审帖。

## 触发条件

`ForumMonitor._check_pre_audit_topics` 每轮主循环执行一次：

1. 读 `monitor.pre_audit_tag` / `monitor.pre_audit_category_path`。任一非空才进入。
2. 拉对应分类下符合标签的帖子，按 `pre_audit_topics` 表去重。
3. 标题黑名单过滤：`monitor.pre_audit_title_filter_keywords` 里任一关键字命中即跳过。
4. 拉详情 → 解析 HTML → 调 [[DataProcessor#parse_pre_audit_readiness]]：
   - 字段值 = "是" → 进流水线
   - 字段值 = "否" → 跳过，下轮重试
   - 字段不存在 → 跳过（视为非预审帖）

## 流水线主体（`run_schema_check` → `process_post`）

```
1. is_post_redfish_related(title, content)
   └ 关键字命中 'redfish' 或 ['bmc','ipmi','rest api','dmtf','@odata.id', ...] 任一
   └ 不命中则直接生成"与 Redfish 无关"结论返回

2. extract_review_points(content)
   └ 在 HTML 内按"评审点 N"标题切片，参见 extract_reviews.py
   └ 只接受 ## / <h3> / 行首 "评审点N" 起头

3. filter_redfish_review_points
   └ 每个评审点的 title+content 检查 'redfish' 关键字
   └ 非 Redfish 评审点丢弃

4. for each redfish review point:
   ├ check_single_review_point:
   │  ├ [1/3] URIGenerator.generate(review_point)  ─→ langchain-openai 调用
   │  │       生成符合 @odata.id/@odata.type 规范的 JSON 示例
   │  ├ [2/3] validate_uri_sample(uri_sample, schema_dir)  ─→ JSONSchemaValidator
   │  │       基于 SchemaFiles/ 做静态 JSON Schema 校验
   │  └ [3/3] check_all_rules(REDFISH_COMPLIANCE_RULES, ...)  ─→ LLM 规则检查
   │           合并 schema 错误进 STATIC_VALIDATION
   ├ _is_api_error 判断是否 API 故障
   │  └ 是 → 重试（缓存 URI 示例和已成功步骤，跳过重做）
   │  └ 否 → 视为业务级失败，进下一个评审点
   └ 重试耗尽（默认 3 次）→ 整帖中止

5. generate_final_result → Markdown 回帖
```

## SchemaFiles 资源

不在仓库内，由 Dockerfile 在镜像构建时拉取：

```
RUN git clone https://gitcode.com/Richardli25/Redfish_SchemaFile.git \
    /app/src/ForumBot/SchemaValidation/SchemaFiles
```

main.py 启动会跑 `check_schema_files` 守卫，目录不存在或为空就拒绝启动。

## 配置覆盖

`Config.configure_from_dict(config['schema_validation'])` 在每次 `run_schema_check` 调用时**重新覆盖**几个 classvar：API key、base_url、模型名、SCHEMA_DIR、OUTPUT_DIR、DISABLE_FILE_OUTPUT、MAX_RETRY、RETRY_DELAY。

`DISABLE_FILE_OUTPUT=True` 是默认值——所有 Schema 验证日志、URI 样本都只在内存中处理，不落盘。这避免了容器升级时残留中间产物。

## 为什么独立于 AIProcessor

- 用的是 `langchain_openai.ChatOpenAI`（带自定义 httpx LoggingClient），而非裸 `openai.OpenAI`。
- 模型名通过 `MODELSCOPE_MODEL` 配置项注入，可能与主业务 `api.model_name` 不同。
- 有自己的注入风险？^[inferred] 这条流水线的输入是论坛帖子的"评审点"，与主流水线一样需要防注入；但当前代码**没有**调用 `check_prompt_injection`，仅在外层 `_process_pre_audit_topic` 走了一次注入检查。

## 失败模式

`_is_api_error` 把以下情况识别为可重试的 API 级错误（非业务失败）：
- URI 生成阶段 status=error
- 规则检查的 error_details 里 message 含 `choices` / `null value` / `rate limit` / `quota` / `429` / `timeout` / `connection` / `insufficient` / `exceeded`
- "空响应" / "empty response" 出现在 message 中（LLM 返回了形式有效但内容空的结果）

业务失败（评审点确实不合规）则直接生成"不通过"段落写入 Markdown 报告，不重试。

## 输出结构

最终 `final_result` Markdown 形如：

```
# 帖子评审结论：<title>
**帖子相关性**：与 Redfish 相关（...）
- 总评审点数: N
## 总体结果：通过/不通过（X/Y 个评审点通过）
### 评审点 1：...
**结果：通过/不通过**
- URI 示例生成：通过
- Schema 验证：通过/不通过（M 项失败）
- 规则合规性检查：通过/不通过
  - **静态验证失败项**：...
  - **规则合规性失败项（必须项）**：...
```

回帖前用前缀"预审答案内容由AI生成，仅供参考：\n"包装。

## 与主流水线的差异

| 维度 | 主流水线 | 预审流水线 |
|---|---|---|
| 检索 | LightRAG + 论坛搜索 | **不检索** |
| 答案 LLM | AIProcessor.call_large_model | URIGenerator + JSONSchemaValidator + check_all_rules |
| 质量门 | 相关性 + 答案质量 | 空响应检测（计数式） |
| 回帖前缀 | "答案内容由AI生成" | "预审答案内容由AI生成" |
| 入库表 | processed_forum_topics | pre_audit_processed_topics |

## 参考

- 实体：[[Redfish]] · JSON Schema
- 模块：[[ForumMonitor]] · [[DataProcessor]]（共享 `parse_pre_audit_readiness`）
