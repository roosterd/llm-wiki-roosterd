---
title: 凭据注入模式_sed与启动后删除
category: synthesis
tags: [system/security, system/cicd, synthesis]
sources:
  - opensourceways/discourse/discourse_config/jenkins/discourse_build.sh
  - opensourceways/discourse/discourse_config/jenkins/build_local.sh
  - opensourceways/discourse/discourse_config/containers/web_only.yml
  - opensourceways/forum-reply-robot/main.py
  - opensourceways/forum-reply-robot/src/utils.py
  - opensourceways/forum-reply-robot/Dockerfile
created: 2026-05-08
updated: 2026-05-08
summary: 两个项目都要把外部凭据塞进容器，但用了完全不同的两种方案——discourse 在构建期 sed 替换 yml 烘焙到镜像；forum-reply-robot 在镜像里携带占位 config，运行时第一步删掉文件。
provenance:
  extracted: 0.6
  inferred: 0.4
  ambiguous: 0.0
---

# 凭据注入模式：sed 与启动后删除

观察到的两种"凭据进容器"的实现，对应不同的运维边界：

## 模式 A：构建期 sed 注入（[[discourse]]）

[[Jenkins构建流水线]] 的核心动作就是**对 `web_only.yml` 做一连串 sed 替换**：

```bash
sed -i "s|DISCOURSE_DB_PASSWORD:.*|DISCOURSE_DB_PASSWORD: $POSTGRE_PASSWORD|" web_only.yml
sed -i "s|DISCOURSE_REDIS_PASSWORD:.*|DISCOURSE_REDIS_PASSWORD: $REDIS_PASSWORD|" web_only.yml
sed -i "s|GIT_USERNAME|$DISCOURSE_GITHUB_USER|" web_only.yml
... 更多
./launcher bootstrap web_only
```

之后 [[Pups模板系统|pups]] 在 bootstrap 阶段把 yml 里的 env 烘焙进镜像（`docker commit`）。

**结果**：生产镜像本身包含明文凭据。

## 模式 B：运行时启动后删除（[[forum-reply-robot]]）

`Dockerfile` `COPY . .` 把 `config/config.yaml`（含**占位**API key）打进镜像；部署方在启动前用 docker secret / k8s secret / 挂载覆盖文件 ^[inferred]，让真值落到容器里。然后 [[forum-reply-robot|main.py]] 第一行业务逻辑：

```python
config = load_config()           # 加载到内存
delete_config_file()             # 物理删除文件
```

**结果**：容器进程内存里有凭据，磁盘上没有。

## 安全模型的本质差异

| 维度 | 模式 A（discourse） | 模式 B（forum-reply-robot） |
|---|---|---|
| 凭据物理位置 | 镜像层 → 容器文件系统 | 仅运行进程内存 |
| 凭据在镜像里？ | **是**（commit 后） | 否（启动后删） |
| 重启行为 | 重启不丢凭据 | 重启需要重新挂载 |
| 镜像泄漏后果 | 立刻泄漏所有密码 | 只泄漏占位星号 |
| 容器内存读取后果 | 一样泄漏 | 一样泄漏 |
| 磁盘静态扫描后果 | 泄漏 | **不泄漏** |
| 横向移动到 DB | 凭 DB_PASSWORD | 凭 DB_PASSWORD（同样）|

模式 A 把凭据安全等同于**镜像访问控制**——只要镜像不被偷，凭据就安全。
模式 B 把凭据安全等同于**进程隔离**——只要进程不被 attach，凭据就安全。

两者**对内存攻击同样脆弱**，但对其他威胁的反应不同。

## 何时选哪种

模式 A 的优势：

- 起容器零依赖（不需要外部 secret manager）
- 重启快
- 凭据轮转 = 重新跑一次 Jenkins
- 适合服务长期运行 + 镜像在私有 registry 的场景

模式 B 的优势：

- 镜像可以放公仓（开源）—— 因为不含真凭据
- 凭据轮转 = 改 secret 后重启容器
- 适合开源项目 + 需要发行镜像让外部用户用的场景

forum-reply-robot 是 opensourceways 自己写的"业务工具"，可能希望源码 + Dockerfile 公开但凭据不公开 —— 模式 B 让公开镜像变得安全。

discourse 是基于上游开源代码，但实例 + 配置是组织私有 —— 模式 A 让构建简单。

## 模式 A 的隐含风险（sed 解析）

`sed "s|VAR:.*|VAR: $VAL|"` 用 `|` 作分隔符。如果 `$VAL` 含 `|` 字符，命令会破坏。`$DISCOURSE_GITHUB_PASS` 是密码，可能包含 `|` `&` `\` 等字符 —— ^[inferred] 这是个**等待发生的 bug**。

正确做法应该是用 `yq` 或 `envsubst`，或至少对 sed 的特殊字符做转义。

## 模式 B 的隐含风险（COPY config.yaml）

`Dockerfile` 的 `COPY . .` 把整个项目（包括 `config/config.yaml`）打进镜像。即使运行时 `delete_config_file()` 删了，**镜像层里依然有它**——`docker history` 或层提取能看到。

如果镜像在公仓，并且某次构建时 config.yaml 不小心提交了真值，则真值永远在镜像层中。^[inferred] 唯一的保护是 `.gitignore` 排除真 config + 用 placeholder 占位 + 部署时挂载真值。

模式 B 的强大之处只在"占位星号"被严格执行时才成立。

## 共同的弱点

两种模式都不防：

- **进程内存读取**：root 在宿主机能 `gcore <pid>` 拿到 Python/Ruby 进程的字符串表
- **环境变量**：discourse 的 env 在 `docker inspect` 里裸露
- **日志泄漏**：开 DEBUG 等级时可能 print 出 config 内容

这些是更深层的"凭据治理"问题，需要 [HashiCorp Vault](https://www.vaultproject.io/) / k8s secret + KMS / aws secrets manager 等专门工具来收敛。

## 启示

可以推荐的"组织级凭据注入约定"：

1. **永远不在仓内提交真凭据**——两个项目都做到了。
2. **永远不在镜像里有真凭据**——只有模式 B 严格满足；模式 A 需要私有 registry 弥补。
3. **运行时凭据来源标准化**：用 secret manager 而不是 sed 替换 yml。
4. **凭据轮转能力**：当前两个项目都没有热轮转，重启或重新构建是唯一方式。

## 相关

- [[Docker容器加固]] · [[discourse_config_镜像加固]] · [[Jenkins构建流水线]]
- [[容器加固策略对比_两个项目]] —— 与本页有重叠，本页关注**凭据存放**，那页关注**最小权限**
