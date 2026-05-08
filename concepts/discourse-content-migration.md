---
title: Discourse内容迁移工具
category: concept
tags:
  - 内容迁移
  - python
  - html转markdown
  - 论坛
summary: 从昇腾社区批量迁移文章到Discourse论坛的Python工具，支持HTML转Markdown、分类映射、自动发布。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/discourse/discourse_config/migrate
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
---

# Discourse内容迁移工具

从昇腾社区（hiascend.com）批量迁移文章到Discourse论坛的自动化工具。

## 核心类

### ArticlePoster

`hiascend_method.py` 实现：

**获取内容**：
- `_request_hiascend_by_id()` — 请求昇腾API
- `get_list()` — 获取话题ID列表
- `get_topic_content()` — 获取话题内容并转换Markdown

**发布文章**：
- `post()` — 通过Discourse API发布

### ElementPost

`auto.py` 定义发布输入：

```python
ElementPost(topic_id, category_id, author)
```

## 内容获取流程

```python
# 1. 请求API
response = request("GET", "https://www.hiascend.com/...get-topic-detail")

# 2. 解析数据
data = response.json().get("data", {}).get("result", {})
title = data.get("title")
html_content = data.get("content")

# 3. 替换动态链接和图片
for href_info in hrefInfoList:
    html_content.replace(f'href="cid:link_{idx}"', f'href="{href}"')

for upload_info in uploadInfoList:
    html_content.replace(f'src="cid:pic_{idx}"', f'src="{filePath}"')

# 4. HTML转Markdown
h = html2text.HTML2Text()
h.ignore_links = False
h.escape_all = True
markdown = h.handle(html_content)
```

## 分类映射

```python
def get_category_mapping():
    return [
        ("0231107350879722104", 17),
        ("0232108043454406162", 19),
        ("0225131451875913067", 22),
        ...
    ]
```

根据话题ID阈值确定目标分类。

## 发布流程

```python
api_url = "https://discuss.mindspore.cn/posts.json"
headers = {
    "Content-Type": "application/json",
    "Api-Key": self.api_key,
    "Api-Username": author,
}
data = {"title": title, "raw": markdown, "category": category_id}
response.post(api_url, headers=headers, json=data)
```

## 批量运行

`auto.py` 主流程：

1. 加载 `data.json` 输入列表
2. 逐条获取内容、发布
3. 成功/失败计数，记录到文件
4. 发布间隔：17280秒（约5小时）

## 依赖库

- `requests` — HTTP请求
- `html2text` — HTML转Markdown
- `logging` — 日志记录

## 目标论坛

- 昇腾社区: `https://www.hiascend.com`
- 目标论坛: `https://discuss.mindspore.cn`

## 相关

- [[projects/discourse]]
- [[concepts/content-migration]]
- [[concepts/html-to-markdown]]
- [[synthesis/LightRAG-×-内容迁移]] — 与LightRAG的对比