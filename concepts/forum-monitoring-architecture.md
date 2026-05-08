---
title: 论坛监控架构
category: concept
tags:
  - 监控
  - 多线程
  - 守护线程
  - flask
summary: 多线程论坛监控系统，包含Flask健康检查端点、守护线程轮询、预审帖子处理。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/src/ForumBot/monitor.py
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/forum-reply-robot/main.py
provenance:
  extracted: 0.80
  inferred: 0.20
  ambiguous: 0.0
---

# 论坛监控架构

`ForumMonitor` 类实现持续论坛帖子监控，采用多线程服务架构。

## 线程架构

```
主线程 (Flask应用，端口5000)
    │
    ├── MonitorThread (守护线程，ForumMonitor.start())
    │       └── 持续轮询循环
    │
    └── SchedulerThread (守护线程，UpdateLightRAGTimer)
            └── 定时增量更新
```

### MonitorThread

```python
class MonitorThread(threading.Thread):
    def __init__(self, monitor):
        self.daemon = True  # 随主程序自动退出
    
    def run(self):
        self.monitor.start()  # 轮询循环
```

## 轮询循环

```python
def start(self):
    while True:
        self._check_new_topics(csv_file)
        self._check_pre_audit_topics()
        time.sleep(check_interval)  # 可配置间隔
```

### 新帖子处理

`_check_new_topics()`:
1. 从数据库加载已存在的帖子ID
2. 通过 `ForumClient.fetch_all_forum_topics()` 获取所有帖子
3. 按ID比较过滤出新帖子
4. 获取每个新帖子的详细信息
5. 通过 `_process_new_topics()` 处理

### 预审帖子处理

`_check_pre_audit_topics()`:
1. 按配置标签和类别路径过滤
2. 检查HTML内容中的"预审就绪"字段
3. 运行 [[Redfish Schema验证]] 流程
4. 发布结构化评审结果

## Flask健康检查端点

| 端点 | 用途 | 响应 |
|---|---|---|
| `/health` | 基本检查 | 200正常运行，503异常 |
| `/health/detail` | 详细状态 | 组件级别状态JSON |

```python
@app.route('/health')
def health_check():
    if service_initialized and monitor_thread.is_alive():
        return jsonify({"status": "healthy"}), 200
    return jsonify({"status": "unhealthy"}), 503
```

## 服务初始化

```python
def initialize_service(config):
    monitor_instance = ForumMonitor(config=config)
    monitor_thread = MonitorThread(monitor_instance)
    monitor_thread.start()
    service_initialized = True
```

## SchemaFiles检查

启动验证确保Schema目录已填充：

```python
def check_schema_files():
    # 验证SchemaFiles目录存在且非空
    # Redfish验证流程必需
```

## 配置参数

```yaml
monitor:
  check_interval: 300  # 秒
  required_tag: [标签列表]
  topic_cutoff_date: "2024-01-01"
  pre_audit_tag: [预审标签]
  pre_audit_category_path: [类别路径]
```

## 相关

- [[projects/forum-reply-robot]]
- [[concepts/ai-processing-pipeline]]
- [[concepts/redfish-schema-validation]]