---
title: IncrementUpdateTimer
category: module
tags: [project/forum-reply-robot, system/scheduler, system/rag]
sources:
  - opensourceways/forum-reply-robot/src/update_lightrag/increment_date_update_timer.py
  - opensourceways/forum-reply-robot/src/update_lightrag/full_data_init.py
  - opensourceways/forum-reply-robot/src/update_lightrag/update_time.py
created: 2026-05-07
updated: 2026-05-07
summary: 每日定时跑论坛 + GitCode 增量同步进 LightRAG；使用 schedule 库 + 后台线程，凭 last_update_time 文件做断点续传。
provenance:
  extracted: 0.9
  inferred: 0.1
  ambiguous: 0.0
---

# IncrementUpdateTimer — 每日增量同步

由两个类协作：

- `UpdateIncrementData`：实际执行的"一次增量同步"逻辑。
- `UpdateLightRAGTimer`：用 [`schedule`](https://pypi.org/project/schedule/) 库挂上每日 18:00（容器 UTC = 东八区凌晨 02:00）触发，循环 `schedule.run_pending()`。

## 启动与挂载

由 [[forum-reply-robot|main.py]] 的 `lightrag_data_update_timer(config)` 在主线程外起一个守护线程跑 `run_scheduler()`：

```python
schedule.every(N).day.at('18:00').do(self.update_increment_data.update_lightrag_task)
while True:
    schedule.run_pending()
    time.sleep(1)
```

`N` 来自 `config.timer.schedule_interval`。

## 单次任务（`update_lightrag_task`）

整体顺序很重要：

1. **门禁检查**：`is_pipeline_status_busy` / `is_all_file_processed` 任一不空闲都直接 return。
2. 清理 `lightrag_root_dir`（保留 `update_time` 文件）。
3. 读取 `last_update_time`（`update_time.py:get_last_update_time`）。
4. 拉 LightRAG 全量映射 `files_id_mapping`。
5. **论坛增量**：`get_new_forum_data(last_time)` —— 翻页只抓 `bumped_at > last_time` 的话题，落本地 JSON。一旦遇到旧帖立即 return（依赖时序排序）。跳过 `pinned` 主题。
6. **生成增量文件清单**（`get_increment_update_file`）：
   - `all_topic_file_name`：远端论坛当前所有 topic 文件名集合。
   - `folder_files`：本地新抓到的文件。
   - **删除集** = `(本地 ∩ LightRAG mapping)` ∪ `(LightRAG 有但远端论坛已不存在)` —— 共同文件因为内容更新所以要先删再上传，孤立文件直接删。
   - **新增集** = 本地所有新抓到的文件（写到 `new_rag_files`）。
7. **GitCode 文档增量**：若 `doc_sync=True`，调 [[GitCode|`GitCodeAPIIncrementFetcher.fetch_and_save_updated_files`]] 用 commits-since + compare API 拉 markdown。
8. 写 `last_update_time`（用 `datetime.now(timezone.utc).isoformat()`）。
9. 删 LightRAG 旧文件 → [[Filter_lightrag_过滤器|关键词过滤]] new_rag_files → [[ImageProcessor|图片处理]] → 上传。

## 时间断点

`update_time` 文件保存 ISO8601 UTC。读取容错：

- 文件不存在 → 用 `config.last_update_time`。
- 文件内容空 → 同上。
- 解析失败 → 同上。

这避免了"删错文件就重新全量抓"的情况，但也意味着如果 update_time 文件脏了，会跳过中间一段时间的更新 ^[inferred]。

## 与全量初始化的耦合

`FullDataUpdate.update_full_data` 在启动时跑一次。**只有当 LightRAG 为空时**它才真的执行内容；否则 `is_lightrag_empty == False` 直接 return。这个守卫意味着重启容器不会重新灌库——后续都靠每日增量保持新鲜。

## 边界

- 不发布回帖、不操作 PostgreSQL 主业务表，只读 / 写 LightRAG + 本地缓存目录 + `update_time` 文件。
- 与 [[ForumMonitor]] 完全异步，二者唯一交集是 `config.retrieval.base_url`（同一 LightRAG 实例）。
