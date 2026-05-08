---
title: AIProcessor
category: module
tags: [project/forum-reply-robot, system/llm, tech/openai-sdk]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/ai_processor.py
created: 2026-05-07
updated: 2026-05-07
summary: AIProcessor 封装 6 个 LLM 调用——摘要/注入检测/答案生成/相关性/质量/总结答案；统一 OpenAI 兼容 SDK + 双模型回退 + token 记录。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# AIProcessor

文件：`src/ForumBot/ai_processor.py`

## 客户端配置

```python
client = OpenAI(base_url=api.base_url, api_key=api.api_key)
model_list = [api.model2_name, api.model_name]   # 主备列表（注意：model2 在前）
```

`api.base_url` 来自 `config/config.yaml`，源码示例指向 `https://api.siliconflow.cn/v1`，模型默认 `Qwen/Qwen3-235B-A22B-Instruct-2507`。

## 6 个方法

| 方法 | 用途 | max_tokens | temperature | 重试策略 |
|---|---|---|---|---|
| `summarize_text` | 用户问题→100 字一句话摘要（无标点） | 默认 | 默认 | 单模型，try/except |
| `check_prompt_injection` | 注入检测，输出 yes/no | 3 | 0.1 | **遍历 model_list**，最后一个失败默认 yes（攻击） |
| `check_answer_relevance` | 答案 vs 检索结果是否相关 | 3 | 默认 | 单模型，失败默认 no |
| `check_answer_quality` | 是否答非所问/回避（"不知道""抱歉"） | 3 | 默认 | 遍历 model_list |
| `call_large_model` | 主回答生成 | — | — | 指数退避 max_retries=3，timeout=600s |
| `summarize_answer` | 从答案里 **原样**提取"总结/解决方案/结论"小节 | 默认 | 默认 | 单模型 |

## 注入防御的双层包装

`check_prompt_injection` 与 `call_large_model` 共用同一套手法：

```python
random_string = ''.join(secrets.choice(letters+digits) for _ in range(16))
system_prompt = f"{system_template}\n用户输入将被封装在以下随机字符串中: {random_string}"
user_input = f"{random_string}\n{title}:{user_question}\n{random_string}"
```

随机串作为"边界标记"让模型把用户输入当数据而非指令。详见 [[提示词注入防御机制]]。

## token 记录

每次成功调用都把 `response.usage.{prompt,completion,total}_tokens` 累加到全局 [[Token使用量追踪|`token_tracker`]]，按 topic_id 索引，最终 `save_token_usage_to_db` 落表。

## prompt 模板风格

源码大量使用"语义化八段式"模板（Role / Background / Profile / Skills / Goals / Constrains / OutputFormat / Workflow）。这是 [[LangGPT结构化提示词模板]] 风格 ^[inferred]作者在多处把整段模板硬编码进字符串。

## 边界

- 不读 DB，不写文件，是无状态服务对象。
- `call_large_model` 的失败语义被下游用作"跳过回复"的信号——返回值若以 `处理失败:` 或 `未知错误:` 开头，[[ForumMonitor#_process_new_topics]] 会跳过当前 topic。
- 模型温度未显式设定（除注入检测）。

## 用户

- [[ForumMonitor]]
- [[ForumBot独立API]]
- [[SchemaValidation_预审流水线]] 通过自己的 `URIGenerator`（`src/ForumBot/SchemaValidation/redfish_uri_generator.py`） 走另一条独立的 LLM 通道（langchain-openai）。
