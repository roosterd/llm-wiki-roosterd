---
title: HiAscend内容迁移脚本
category: migration
tags: [project/discourse, system/migration, tech/html2markdown]
sources:
  - opensourceways/discourse/discourse_config/migrate/auto.py
  - opensourceways/discourse/discourse_config/migrate/hiascend_method.py
created: 2026-05-07
updated: 2026-05-07
summary: 两个 Python 脚本把华为 hiascend.com 论坛的文章批量迁移到 discuss.mindspore.cn Discourse 实例——按位置映射到目标 category，HTML 转 Markdown 后 POST /posts.json，每次发布间隔 17280 秒。
provenance:
  extracted: 0.9
  inferred: 0.1
  ambiguous: 0.0
---

# HiAscend 内容迁移脚本

`discourse_config/migrate/` 下的两个 Python 脚本，把外部论坛内容迁移到 Discourse。

## 文件分工

| 文件 | 职责 |
|---|---|
| `hiascend_method.py` | `ArticlePoster` 类：拉 HiAscend 原文、HTML→Markdown、`POST /posts.json` 发 Discourse |
| `auto.py` | `ElementPost` / `main`：生成发布任务列表（data.json）+ 批量执行 |

## 两阶段工作流

### 阶段 1：生成任务清单（`create_input_list`）

```python
poster = ArticlePoster()
id_list = poster.get_list(map_topic_id)        # 拉"地图文章"里的话题链接
for tid in id_list:
    category_id = determine_category(id_list, tid)
    author = get_random_author()               # ["Hanshize","chengxiaoli","Skyti","huan666"]
    input_list.append(ElementPost(tid, category_id, author))
random.shuffle(input_list)
open("data.json","w").write(json.dumps(x, indent=4))
```

`determine_category` 很特别：按 `topic_id` 在列表中的**位置**决定 category。阈值表是硬编码的：

```python
[("0231107350879722104", 17), ("0232108043454406162", 19),
 ("0225131451875913067", 22), ("0215111067861669006", 24),
 ("0230108043108840149", 20)]
```

逻辑："我在列表中的位置**早于**这个阈值 id 的位置" → 归类到阈值对应的 category。默认回落到 23。

^[inferred] 这些阈值 id 是 HiAscend 原论坛的"分节首帖"——一张"地图文章"里按顺序罗列了各分节的起始帖子，脚本借此把同一分节的所有帖子归到同一个 Discourse category。这是一种**位置拓扑迁移**而非按标签/分类迁移。

### 阶段 2：批量发布（`main`）

```python
for article_data in loaded_data:
    content = poster.get_topic_content(article_data["topic_id"])
    if not content or not content.get("markdown"):
        continue
    result = poster.post(content=content, category_id=..., author=...)
    if result["success"]:
        time.sleep(17280)      # 每成功一篇等 17280 秒 ≈ 4.8 小时
```

`17280` 约等于 4.8 小时。^[inferred] 这是为了：

- 绕过 Discourse 的新用户发帖频率限制
- 在发布时间上自然分散，避免所有帖子同一时刻冒出来

失败不等待，直接下一篇。成功/失败分别追加到 `s.txt` / `e.txt`（纯标题列表）。

## HiAscend API 契约（推断）

```
GET https://www.hiascend.com/ascendgateway/ascendservice/devCenter/bbs/servlet/get-topic-detail
    ?topicId=<id>
Header: User-Agent: (browser ua), Referer: https://www.hiascend.com
```

响应结构（基于代码反推）：

```json
{
  "data": {
    "result": {
      "title": "...",
      "content": "<html>...",
      "hrefInfoList": [{"href": "/path/to/xxx/0231..."}],
      "uploadInfoList": [{"filePath": "https://..."}]
    }
  }
}
```

## HTML → Markdown

内容里有 `cid:link_N` / `cid:pic_N` 占位符，脚本先用 hrefInfoList / uploadInfoList 替换回真实 URL，然后用 html2text：

```python
h = html2text.HTML2Text()
h.ignore_links = False
h.escape_all = True         # 转义特殊字符
h.body_width = 0            # 禁用自动换行
h.bypass_tables = False
markdown = h.handle(html_content)
```

## 发布到 Discourse

```python
api_url = f"{self.base_url}/posts.json"        # base_url = "https://discuss.mindspore.cn"
headers = {
    "Api-Key": self.api_key,
    "Api-Username": author,
}
data = {"title": ..., "raw": markdown, "category": category_id}
response = self._session.post(api_url, json=data, timeout=30)
```

然后用 `topic_id` + `topic_slug` 拼出 Discourse 里的新 URL。

## 目标实例的不一致

base_url 写死 `https://discuss.mindspore.cn`，**不是**部署架构指向的 `discourse.test.osinfra.cn`。^[ambiguous] 可能的解释：

1. 这批脚本是历史归档（迁移到 mindspore 论坛时的一次性脚本，随项目仓沉淀下来）。
2. opensourceways 同时维护多个 Discourse 实例，`discourse_config` 仓是通用配置仓，迁移脚本服务于其中一个具体实例。

## 与 [[forum-reply-robot]] 的发帖路径对照

两个项目都要 `POST /posts.json`，但目的不同：

| 维度 | HiAscend 迁移 | forum-reply-robot |
|---|---|---|
| 发起时机 | 一次性迁移 | 持续监听论坛新帖 |
| 数据来源 | HiAscend HTML → html2text | 自建 LLM + RAG 生成 |
| 频率限制 | 每篇 4.8 小时硬 sleep | 每轮循环 `monitor.check_interval` |
| author | 从 4 人池中随机选 | 固定机器人账号 |
| 失败兜底 | 记录到 e.txt | 不入 processed 表以便下轮重试 ^[inferred] |

共同点是都用 `Api-Key` + `Api-Username` 头做鉴权——这是 Discourse 的标准管理员 API 机制。

## 凭据

`self.api_key = ""` —— 代码里空串。^[inferred] 实际使用时需要外部注入（环境变量或 sed 替换），源码中未体现注入机制。

## 相关

- [[Discourse论坛API]]
- [[forum-reply-robot]]（另一个直接用 Discourse API 的系统）
