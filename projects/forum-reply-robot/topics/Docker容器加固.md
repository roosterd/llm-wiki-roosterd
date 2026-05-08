---
title: Docker容器加固
category: topic
tags: [project/forum-reply-robot, system/security, tech/docker]
sources:
  - opensourceways/forum-reply-robot/Dockerfile
  - opensourceways/forum-reply-robot/main.py
  - opensourceways/forum-reply-robot/src/utils.py
created: 2026-05-07
updated: 2026-05-07
summary: forum-reply-robot 的 Dockerfile 通过非 root 用户、移除编译器、删 dpkg、严格 chmod、umask 0027、运行后删配置等手段做容器加固。
provenance:
  extracted: 1.0
  inferred: 0.0
  ambiguous: 0.0
---

# Docker 容器加固

`Dockerfile`（基础镜像 `python:3.9-slim`）做了多项收紧措施，远超开箱即用模板。

## 用户与 shell

```dockerfile
RUN groupadd -g 1000 appuser && \
    useradd -u 1000 -g appuser -s /sbin/nologin appuser
```

UID/GID 显式 1000；shell 设为 `/sbin/nologin`——即使 docker exec 进容器也不能拿到交互 shell。

```dockerfile
RUN echo "umask 0027" >> /etc/bashrc
RUN echo "set +o history" >> /etc/bashrc
```

新建文件默认权限 `750/640`；禁用 bash history。

## 移除构建工具

构建后立即删除编译器和静态分析工具：

```
/usr/bin/{ar,cpp,gcc,ld,objdump,readelf,rpcgen}
/usr/lib/{compat-ld/ld,cpp,gcc}
/usr/libexec/gcc, /usr/share/{gcc,gdb,doc/gcc,doc/cpp,doc/binutils}
```

理由：业务镜像不需要在生产环境编译——编译器留着就给攻击者多了一组武器。

## 删除调试器和动态执行器

```
/usr/local/lib/python3.9/{bdb.py, pdb.py, timeit.py, trace.py, tracemalloc.py}
```

避免攻击者用 `python -m pdb` 进入交互调试。

## 削掉 dpkg

```
rm -rf /var/lib/dpkg/triggers/Lock /var/cache/debconf/* /var/log/apt/*
find /usr/{bin,sbin} -name "*dpkg*" -delete
```

让攻击者无法在容器内安装新包。

## 强制权限

```dockerfile
chmod -R 750 /app           # app 根
chmod -R 700 /app/config    # 配置目录只读所有者
chmod -R 600 /app/config/config.yaml
chmod -R 700 /app/data /app/data/forum_data /app/lightrag_data /app/lightrag_data/rag_data
find /app/data/forum_data -type f -exec chmod 600 {} \;
rm -rf /app/data/forum_data/lost+found
```

## SchemaFiles 拉取

业务依赖一份外部 JSON Schema 仓，构建时 clone：

```dockerfile
RUN rm -rf /app/src/ForumBot/SchemaValidation/SchemaFiles && \
    git clone https://gitcode.com/Richardli25/Redfish_SchemaFile.git /app/.../SchemaFiles && \
    rm -rf /app/.../SchemaFiles/.git && \
    chown -R appuser:appuser /app
```

clone 后**立即删 .git**——只留下产物，避免镜像里带外部 git 历史和远程信息。

## 启动后删配置

[[forum-reply-robot|main.py]] 的入口逻辑里，`load_config()` 之后立刻调 `delete_config_file()`（定义在 `src/utils.py`）：

```python
config = load_config()
delete_config_file()
os.makedirs('data/forum_data', exist_ok=True)
...
```

把 `config/config.yaml` 物理删掉，敏感字段（API key、DB 密码）留在内存里，磁盘上不再有副本。再加上 chmod 700 对配置目录的限制，攻击者即使获得文件系统读权限也拿不到 config。

## 运行用户

```dockerfile
USER appuser
EXPOSE 5000
CMD ["python", "main.py"]
```

最终是非 root + 仅暴露 5000 端口（[[forum-reply-robot|main.py]] 内部用 `get_best_private_ip` 绑定 10.x 或 192.168.x，理论上还能进一步只在私网监听）。

## 仍存在的风险

- 配置删除只防"磁盘静态读取"，不防 `/proc/<pid>/maps` 内存读取（需要 root，但容器逃逸场景下可能） ^[inferred]。
- `gcc` 等被删，但 `pip install` 仍可工作（轮子已经下完且解释器自带）。
- `git` 没有被删——业务里 `_sync_csv_to_git_repo` 仍需要它。

## 相关

- [[forum-reply-robot]]
- 与 [[discourse]] 项目里 [[discourse_docker]] 的对比：discourse 的 launcher 是把整个 Discourse 跑在 Docker 里的工具，关心的是 Rails app + Postgres + Redis 的组合；本项目只是单一 Python 业务容器，所以加固策略更偏向"减少攻击面"而非"多服务编排"。
