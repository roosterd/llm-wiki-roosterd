---
title: discourse_config_镜像加固
category: deployment
tags: [project/discourse, system/security, tech/docker]
sources:
  - opensourceways/discourse/discourse_config/Dockerfile
  - opensourceways/discourse/discourse_config/run
  - opensourceways/discourse/discourse_config/discourse
  - opensourceways/discourse/discourse_config/rails
  - opensourceways/discourse/discourse_config/00-ensure-links
  - opensourceways/discourse/discourse_config/containers/web_only.yml
created: 2026-05-07
updated: 2026-05-07
summary: discourse_config/Dockerfile 在官方 web_only 镜像之上做大量加固——切非 root + 删 sudo + 删编译/调试/抓包工具 + 收紧文件权限 + 禁 cron/rsyslog + 强制 TLSv1.2+。
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
---

# discourse_config 镜像加固

`opensourceways/discourse/discourse_config/Dockerfile` 是阶段 2 镜像，基础是 `local_discourse/web_only:latest`（pups bootstrap 阶段产出）。它做了一系列硬化措施。

## 升级 PostgreSQL 客户端

```dockerfile
DEBIAN_FRONTEND=noninteractive apt purge -y postgresql-client-15 && \
DEBIAN_FRONTEND=noninteractive apt install -y postgresql-client-16
```

把 pg 客户端从 15 升到 16，匹配生产环境的 PG 16 服务端版本。

## 切换非 root 用户

阶段 1 镜像默认 `root`。阶段 2 把所有相关目录 `chown -R discourse:discourse` 后 `USER discourse`。这是非平凡的——Discourse 上游 standalone 容器很多服务都假设 root。

需要顺手处理：

- `nginx.conf` 的 `user www-data;` 行被注释掉。
- `/etc/runit/1.d`、`/etc/service`、`/var/log`、`/var/lib`、`/var/run`、`/run`、`/tmp`、`/dev`、`/var/spool`、`/etc/ssl` 全部 chown 到 discourse。
- `/var/log/{nginx,syslog,auth.log,kern.log}` 提前 touch 并改 owner——否则启动时 nginx 写日志会失败。
- 删 `/etc/service/rsyslog` 与 `/etc/service/cron`：它们要 `seteuid`，非 root 起不来。
- 删 `/etc/runit/1.d/00-fix-var-logs`（上游脚本会 chown 回 root）。

## 弃用 sudo

```dockerfile
DEBIAN_FRONTEND=noninteractive SUDO_FORCE_REMOVE=yes apt-get purge -y sudo
```

容器内根本不打算让 discourse 用户提权，索性卸掉。

## 卸调试 / 编译 / 网络抓包工具

```dockerfile
apt-get purge -y \
  build-essential cmake make autoconf automake libtool pkg-config \
  flex mcpp gcc g++ cpp binutils \
  gdb strace ltrace tcpdump nmap netcat-openbsd \
  wireshark-common wireshark rpcbind
```

理由对应攻击场景：编译器（编译漏洞利用）、调试器（attach 到 unicorn 偷数据）、抓包工具（截取明文）、扫描器（横向移动）。

## TLS 版本收紧

```
sed -i 's|ssl_protocols .*|ssl_protocols TLSv1.2 TLSv1.3;|' /etc/nginx/nginx.conf
sed -i 's|ssl_protocols .*|ssl_protocols TLSv1.2 TLSv1.3;|' /etc/nginx/conf.d/discourse.conf
```

禁用 TLSv1.0 / TLSv1.1。

## umask 与 history

```
echo "umask 0027" >> /home/discourse/.bashrc
echo "set +o history" >> /home/discourse/.bashrc
sed -i "s|HISTSIZE=1000|HISTSIZE=0|" /home/discourse/.bashrc
```

新建文件 750/640；禁 bash history。

## discourse 用户密码策略

```
chage --maxdays 30 discourse  # 强制 30 天换密码
passwd -l discourse           # 锁定密码（不让本地登录）
usermod -s /sbin/nologin sync # sync 用户 shell 改成 nologin
```

## 文件权限矩阵

```
/var/www/discourse  目录 750  可执行 750  其他 640
/etc/nginx           目录 750  可写 640    只读 400
/var/{backups,local,mail,nginx,www}  目录 750  文件 640
/home/discourse      目录 750  文件 640
```

## 修补一个具体的小 bug

```
sed -i "/def get(ip)/a \\    return nil if ip == '0.0.0.0'  # ignore all-zero IP" \
    /var/www/discourse/lib/discourse_ip_info.rb
```

在 `DiscourseIpInfo.get(ip)` 函数定义后插入 `return nil if ip == '0.0.0.0'`。这是个对 MaxMind 查询接口的小修补（^[inferred] 全零 IP 查 GeoIP 会拿到无意义数据）。

## 启动脚本配套

| 文件 | 作用 |
|---|---|
| `discourse_config/run` | 替换 `/etc/service/unicorn/run`：先 db:migrate / assets:precompile（若启用），最后 `unicorn_launcher` |
| `discourse_config/discourse` | `/usr/local/bin/discourse`：`bundle exec script/discourse "$@"` 包装器 |
| `discourse_config/rails` | `/usr/local/bin/rails`：`bundle exec script/rails "$@"` 包装器 |
| `discourse_config/00-ensure-links` | `/etc/runit/1.d/00-ensure-links`：用符号链接把 `/var/lib/logrotate`、`/var/spool/anacron`、`/shared/log/rails`、`/shared/uploads`、`/shared/backups` 指到共享卷 |

## web_only.yml 的关键配置点

| 字段 | 值 | 说明 |
|---|---|---|
| `params.version` | `v2026.2.1` | Discourse 应用版本 tag（pups 在 bootstrap 时 checkout 这一版） |
| `UNICORN_WORKERS` | 2 | 主进程数 |
| `UNICORN_SIDEKIQS` | 2 | 后台任务进程 |
| `UNICORN_SIDEKIQ_MAX_RSS` | 1000 | sidekiq 单进程上限 1G |
| `DISCOURSE_HOSTNAME` | `discourse.test.osinfra.cn` | 当前是测试环境 |
| 插件 hook | clone 3 个仓 | docker_manager、discourse-easecheck（私有，需 GIT 凭据）、discourse-translator |

## 与 [[forum-reply-robot]] 项目的 [[Docker容器加固]] 对照

两个项目都有"加固容器"，但目标不同：

| 维度 | discourse_config | forum-reply-robot |
|---|---|---|
| 基础镜像 | discourse/base（自带 runit、ruby、rails、nginx） | python:3.9-slim |
| 用户 | discourse（来自 base 镜像） | appuser（自建） |
| 删工具 | 大头是网络抓包/扫描工具 | 大头是 dpkg / apt 包管理 |
| 删 sudo | 是（包级别 purge） | 否（基础镜像没装） |
| TLS 收紧 | 是（nginx.conf） | 不适用（无 TLS 终结） |
| 启动脚本删 config | 否 | 是（main.py 启动后 rm config.yaml） |

更深层：discourse 是**多人共享的服务**，加固重点是"内部用户/进程的最小权限"；forum-reply-robot 是**单容器单进程**，加固重点是"敏感凭据不落盘"。
