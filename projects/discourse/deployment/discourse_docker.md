---
title: discourse_docker
category: deployment
tags: [project/discourse, tech/docker, tech/pups]
sources:
  - opensourceways/discourse/discourse_docker/README.md
  - opensourceways/discourse/discourse_docker/launcher
  - opensourceways/discourse/discourse_docker/samples/web_only.yml
  - opensourceways/discourse/discourse_docker/samples/data.yml
  - opensourceways/discourse/discourse_docker/samples/standalone.yml
created: 2026-05-07
updated: 2026-05-07
summary: 上游 discourse/discourse_docker 的本地镜像——用 launcher 脚本 + pups YAML 模板管理 Discourse 容器生命周期（bootstrap/start/stop/rebuild）。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# discourse_docker（上游镜像工具）

`opensourceways/discourse/discourse_docker/` 是官方 [discourse/discourse_docker](https://github.com/discourse/discourse_docker) 仓的镜像。本项目当作"vendor 进来的依赖"使用——`launcher` 脚本是真正调 docker 的那层。

**不要直接修改这里**——如果要加定制，应该改 [[discourse|discourse_config]] 子仓。

## `launcher` 脚本

单文件 bash（~24KB），支持的子命令：

| 命令 | 作用 |
|---|---|
| `bootstrap <config>` | 基于 `containers/<config>.yml` + pups 模板构建镜像 `local_discourse/<config>:latest` |
| `start <config>` / `stop` / `restart` / `destroy` | 容器生命周期 |
| `enter <config>` | 进入容器 shell |
| `logs <config>` | docker logs |
| `rebuild <config>` | destroy → bootstrap → start 一条龙 |
| `cleanup` | 清理停超过 24 小时的容器 |
| `start-cmd` | 生成但不执行 docker run 命令，便于调试 |

关键常量（在脚本顶部）：

```
pups_version='v1.0.3'
docker_min_version='20.10.0'
docker_rec_version='24.0.7'
image="discourse/base:2.0.20250226-0128"    # 基础镜像，会被 Jenkins 覆盖
```

安全检查：config 名不允许大写、空格、特殊字符（`[[:upper:]/ !@#$%^&*()+~\`=]`）。

## 目录结构

```
discourse_docker/
├── launcher                 ← 主脚本
├── containers/              ← 你的容器定义（空，由 config 填充）
├── cids/                    ← 容器 ID 记录（docker 的 "pid" 等价物）
├── samples/                 ← 示例配置
│   ├── standalone.yml           单容器全家桶
│   ├── web_only.yml             仅 Rails+nginx
│   ├── data.yml                 仅 pg+redis
│   ├── redis.yml                仅 redis
│   └── mail-receiver.yml        邮件接收
├── templates/               ← pups 模板（postgres/redis/web/ssl/ratelimit/...）
├── shared/                  ← 给容器挂载的持久化数据（uploads、log、backups）
├── image/                   ← Dockerfile (discourse/base 基础镜像来源)
├── scripts/                 ← launcher 的 bash 补全
└── tests/                   ← launcher 本身的测试
```

## 模板系统（Pups）

模板是 YAML 文件，可以 composable：

```yaml
templates:
  - "templates/postgres.template.yml"
  - "templates/web.template.yml"
  - "templates/web.ratelimited.template.yml"
  - "templates/web.ssl.template.yml"
```

每个模板声明自己的 `run:` 步骤（sed、file、exec、...），被 [pups](https://github.com/discourse/pups) 合并执行。

其他重要 section：

- `params:` — 变量，能被后续 `$VAR` 引用（如 `version: tests-passed` 定 Discourse 应用版本）
- `env:` — 环境变量，烘焙进容器
- `expose:` / `volumes:` / `links:` / `labels:` — docker run 参数
- `hooks:` — `before_code` / `after_code` 等生命周期钩子，常用来 clone plugin
- `run:` — bootstrap 时跑一次

详见 [[Pups模板系统]]。

## opensourceways 的选择

在 [[Discourse部署架构]] 里，opensourceways 用：

- `standalone.yml` ❌ — 单容器塞全家桶，不用
- `web_only.yml` ✅ — Rails+nginx 专用容器
- `data.yml` ❌ — 没用这个，PG/Redis 跑在独立主机（`192.168.1.38` / `192.168.1.37`）

这种分布式形态与官方 README 里"Multiple Containers"段落描述一致，目的是：

- 升级 Web 容器时 DB 不动 → 最小化停机时间
- 跨主机扩展

## 容器 ID 记录

`cids/<config>_bootstrap.cid` 保存 bootstrap 时用的容器 ID；rebuild / destroy 都会读它找目标容器。如果这个文件脏了或丢了，launcher 会拒绝执行某些命令。

## 与 discourse_config 的边界

| 职责 | 仓 |
|---|---|
| launcher 逻辑、pups 模板、示例 | discourse_docker（上游，vendor 进来） |
| opensourceways 自己的 web_only.yml | discourse_config/containers/ |
| 对 web_only 镜像做二次加固 | discourse_config/Dockerfile |
| Jenkins 脚本 | discourse_config/jenkins/ |
| web.ssl 模板的本地定制版（归档？） | discourse_config/templates/ |

**重要**：`discourse_config/jenkins/build_local.sh` 用 `cp` 把 yml 从 discourse_config 拷到 `../../containers/` —— 说明运行时布局是 `discourse_docker/` 和 `discourse_config/` 同层，build_local.sh 在 `discourse_config/jenkins/` 下，相对路径 `../../containers/` 指的是 `discourse_docker/containers/`。

## 参考

- [[Pups模板系统]]
- 上游 docs: https://meta.discourse.org/t/-/14857
