---
title: ForumMonitor
category: module
tags: [project/forum-reply-robot, system/scheduler, system/orchestration]
sources:
  - opensourceways/forum-reply-robot/src/ForumBot/monitor.py
created: 2026-05-07
updated: 2026-05-07
summary: ForumMonitor 是在线回复轴的总编排——while 循环每 N 秒拉新帖、跑标准回复流水线、跑预审分支，KeyboardInterrupt 才会停。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# ForumMonitor

文件：`src/ForumBot/monitor.py`

## 角色

总编排器，由 [[forum-reply-robot|main.py]] 启动后置入 `MonitorThread` 守护线程。它持有 [[ForumClient_Discourse_API|ForumClient]]、[[AIProcessor]]、[[DataProcessor]] 三个组件，并直接调用 `git` 子命令做 CSV 同步。

## 启动顺序

```python
__init__:
  config = config or load_config(file)
  forum_client = ForumClient(config)
  ai_processor = AIProcessor(config)
  data_processor = DataProcessor(config)
  data_processor.create_tables()        # 启动时建表（若不存在）
  git_path = shutil.which('git')        # 用绝对路径调 git，warn 即可
```

## 主循环

`start()` 是一个 `while True`：

1. `_check_new_topics(csv_file)` — 标准回复流水线（详见 [[数据流与处理流水线]]）。
2. `_check_pre_audit_topics()` — 预审分支（详见 [[SchemaValidation_预审流水线]]）。
3. `time.sleep(monitor.check_interval)`。
4. `KeyboardInterrupt` 退出循环；其他 `Exception` 仅日志、继续 sleep 后重试。

## 三个核心私有方法

### `_check_new_topics`
- `load_existing_data` 拿 `forum_topics.id` 集合（DB 失败则跳过本轮）。
- `fetch_all_forum_topics` 抓所有分类 + 标签过滤 + cutoff_date 过滤。
- 与已存在 id 取差集 → `new_topics`。
- 对每个 new topic 拉 `fetch_topic_details`，拼 `extracted_data`，写 CSV + DB。
- 调 `_process_new_topics(extracted_data)`。

注意：源码里有一段被注释的"基于 processed_forum_topics 找未处理帖"逻辑，目前只按 forum_topics 差集判断。^[inferred] 上线时简化为"看见即视为已处理"。

### `_process_new_topics`
对每个 topic 顺次执行 11 步流水线：注入检测 → 摘要 → 论坛搜索 → LightRAG 检索 → 拼 prompt → 大模型 → 相关性检查 → 质量检查 → 摘要回答 → 回帖 → 写库。详见 [[数据流与处理流水线]]。

### `_generate_related_links`（**未在主流程被调用**）
读 LightRAG chunks 的 `file_path` 提 topic_id 拼成论坛 URL，再补充搜索结果 URL，按以下优先级合并到 5 条：

1. KG topic 链接（先按 vote_threshold = 5 取，最多 4 条）
2. 搜索结果（最多 5 条，过滤 `news`）
3. 兜底再补搜索 / KG 直到凑齐 5 条

源码里 `_process_new_topics` **没有调用它**——回帖的"相关链接"段落实际上没出现。^[ambiguous] 是回归还是预留，无注释说明。

### `_sync_csv_to_git_repo`
用 subprocess 调 `git`：fetch → reset --hard origin/main → 重写 CSV（UTF-8 BOM）→ add → diff --cached --exit-code → commit → push。`branch` 必须匹配 `^[a-zA-Z0-9_-]+$`，`commit_message` 长度 ≤1000，避免命令注入；`csv_relative_path` 不允许 `..`。当前 `_process_new_topics` 里这段被注释掉，未启用。

## 边界

- 不持有 LightRAG 的写权限，只读取 retrieval 结果。
- 不直接发回帖以外的论坛写操作（不修改帖子、不删评论）。
- 配置文件路径相对工作目录，启动后被删（见 [[forum-reply-robot]]）。

## 引用方

- [[forum-reply-robot|main.py]] 在 `MonitorThread` 中包装运行。
- [[ForumBot独立API|standalone_api]] **不**用 ForumMonitor，只用其底层组件。
