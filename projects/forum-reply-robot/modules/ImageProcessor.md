---
title: ImageProcessor
category: module
tags: [project/forum-reply-robot, system/multimodal, system/llm]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/image_processor.py
  - opensourceways/forum-reply-robot/src/update_lightrag/image_processor.py
created: 2026-05-08
updated: 2026-05-08
summary: forum-reply-robot 有两个独立的 ImageProcessor——主流水线版（在线，针对帖内图）和 LightRAG 版（离线，处理索引文档里的图），共享多模态模型回退机制。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# ImageProcessor

[[forum-reply-robot]] 里有**两个**叫 `ImageProcessor` 的类，分别在不同模块：

| 类 | 文件 | 调用上下文 |
|---|---|---|
| 主流水线版 | `src/ForumBot/image_processor.py` | 在线处理 [[DataProcessor#extract_topic_data|新帖]] 中的 `<img>` 与 lightbox 链接 |
| LightRAG 版 | `src/update_lightrag/image_processor.py` | 离线处理 [[IncrementUpdateTimer|增量同步]] 抓回的 topic.json 文件里的图片 |

## 共同设计

两边都有：

- 用 `openai.OpenAI(base_url, api_key)` 调多模态接口。
- 维护 3 个模型回退列表 `[model1, model2, model3]`（`config.image_processing.*`）。
- 失败按顺序换下一个，最后一个仍失败时抛异常或返回原 URL。

## 不同点

| 维度 | 主流水线版 | LightRAG 版 |
|---|---|---|
| 输入识别正则 | `\[img: \((.*?)\)\]`（占位符） | `https?://...\.(png|jpg|jpeg|gif|bmp|webp)`（裸 URL） |
| 上下文区分 prompt | 是（user_question / best_answer 不同 prompt） | 否（统一 prompt） |
| 用户头像处理 | URL 含 `user_avatar` → 删除 | 无此判断 |
| token 记录 | 是（[[Token使用量追踪]]） | **否** |
| 输入对象 | 单段文本 | 整个 topic.json 文件（递归处理 `question` + `reply_posts[].text`） |

## 主流水线版的"上下文 prompt"

```python
if "user_question" in context:
    prompt = "请详细描述这张图片中的内容，这是一张技术论坛中的截图..."
elif "best_answer" in context:
    prompt = "请分析这张图片中的技术内容..."
else:
    prompt = "请描述这张技术图片的内容..."
```

这区分让模型对"用户提问的截图"（关注错误信息）和"答案截图"（关注解决方案）使用不同的提取策略。

## LightRAG 版的输入差异

主流水线版工作在已经被 [[DataProcessor#process_html_content_with_image_links]] 转换过的占位符 `[img: (url)]` 之上；LightRAG 版直接对原始 JSON 里的 URL 工作。这是因为它处理的输入是 [[IncrementUpdateTimer|增量同步]] 直接落盘的 topic.json，没经过 HTML→占位的中间步。

## 隐藏不一致

LightRAG 版**不**记录 token 用量，意味着离线处理的图片识别成本不会出现在 `consume_tokens_topic` 表里 ^[inferred]。这让总成本审计有盲区。

## 相关

- 共用：[[Token使用量追踪]]（仅主版用）· [[AIProcessor]] 用同一套 model 回退模式但调文本模型
- 调用方：[[DataProcessor]]（主版）· [[IncrementUpdateTimer]] 与 [[双轨摄入_RAG索引_搜索|FullDataUpdate]]（LightRAG 版）
