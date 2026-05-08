---
title: Jenkins构建流水线
category: deployment
tags: [project/discourse, tech/jenkins, system/cicd]
sources:
  - opensourceways/discourse/discourse_config/jenkins/discourse_build.sh
  - opensourceways/discourse/discourse_config/jenkins/build_local.sh
  - opensourceways/discourse/discourse_config/containers/web_only.yml
created: 2026-05-07
updated: 2026-05-07
summary: Jenkins 流水线接收 9 个敏感参数 sed 注入 web_only.yml，启动 Redis 容器（生产用 swr.cn-north-4 镜像），调用 ./launcher bootstrap 完成镜像构建。
provenance:
  extracted: 0.9
  inferred: 0.1
  ambiguous: 0.0
---

# Jenkins 构建流水线

`discourse_config/jenkins/discourse_build.sh` 是 [[discourse]] 项目在 Jenkins 上的入口脚本。

## 调用契约

```
discourse_build.sh <workspace> <discourse_base_image> <maxmind_key> \
                   <postgre_user> <postgre_pass> \
                   <github_user> <github_pass> \
                   <developer_emails> <redis_password>
```

参数校验：必须传 9 个，否则 exit 1。^[ambiguous] 但脚本第一行注释里只列了 8 个名字，第 9 个 `redis_password` 是后加的——脚本签名与注释存在不一致。

## 步骤

```
cd $WORKSPACE
sed -i "s|image=...|image=$DISCOURSE_BASE_IMAGE|" ./launcher        ← 替换基础镜像
cd containers
sed -i "s|DISCOURSE_MAXMIND_LICENSE_KEY:.*|...|" web_only.yml
sed -i "s|DISCOURSE_DEVELOPER_EMAILS:.*|...|" web_only.yml
sed -i "s|DISCOURSE_DB_USERNAME:.*|...|" web_only.yml
sed -i "s|DISCOURSE_DB_PASSWORD:.*|...|" web_only.yml
sed -i "s|DISCOURSE_REDIS_PASSWORD:.*|...|" web_only.yml
sed -i "s|DISCOURSE_DB_HOST:.*|192.168.1.38|" web_only.yml          ← 内网 PG IP 硬编码
sed -i "s|DISCOURSE_REDIS_HOST:.*|192.168.1.37|" web_only.yml       ← 内网 Redis IP 硬编码
sed -i "s|GIT_USERNAME|$DISCOURSE_GITHUB_USER|" web_only.yml
sed -i "s|GIT_PASSWORD|$DISCOURSE_GITHUB_PASS|" web_only.yml
                                                                    ↑ for plugin clone
docker pull / docker run discourse-redis (if not running)           ← 旁路启 Redis
cd ..
./launcher bootstrap web_only
```

## 启 Redis 旁路

```bash
if ! docker ps --format '{{.Names}}' | grep -q discourse-redis; then
  docker pull swr.cn-north-4.myhuaweicloud.com/opensourceway/discourse/redis:7.0.5
  docker run -d --restart=always -p 6379:6379 --name discourse-redis \
    swr.cn-north-4.myhuaweicloud.com/opensourceway/discourse/redis:7.0.5 \
    redis-server --protected-mode no
fi
```

镜像源：**SWR**（华为云容器镜像服务，cn-north-4 = 北京四区）。组织名 `opensourceway`（注意没有 s 后缀）。

注意 `--protected-mode no` —— Redis 不开保护模式。配合上面 `DISCOURSE_REDIS_PASSWORD` 注入，鉴权交给 Discourse 侧带密码访问。

## 安全关切

`sed -i "s|...:.*|... $POSTGRE_PASSWORD|"` 这种参数化方式如果密码里含 `|` 字符就会破坏 sed 命令本身 ^[inferred]。脚本没做转义。

`build_local.sh` 是开发者本地版本：

- 拷贝 `discourse_config/containers/web_only.yml` 到 `discourse_docker/containers/web_only.yml`。
- 用 sed 取消注释 `redis.template.yml` 与 `postgres.template.yml`（让单容器跑全部服务）。
- 注释掉 `discourse-easecheck` 的 git clone 行（私有 plugin 本地构建跳过）。
- `cd ../../ && ./launcher bootstrap web_only`。

## 凭据落盘风险

bootstrap 之后 `web_only.yml` 里包含明文密码——如果工作目录有备份机制就会留痕。^[inferred] Jenkins 的 workspace 通常会被覆盖，但 `cids/` 不会自动清理。生产层应该在 bootstrap 完成后立即清理 yml ^[ambiguous] 但脚本里没写。

## 与 [[forum-reply-robot]] 项目的对照

forum-reply-robot 仓内**没有 Jenkins 脚本**——构建是它的 `Dockerfile` 由调用方（可能是同一个 Jenkins 的另一个 job）触发。两者的"凭据注入风格"也不一样：

| 项目 | 凭据注入方式 |
|---|---|
| discourse | sed 替换 yml 占位，bootstrap 时烘焙到镜像 |
| forum-reply-robot | 配置文件挂载/COPY 到容器，[[forum-reply-robot|main.py]] 启动后 [[Docker容器加固|物理删除]] |

## 链接

- [[Discourse部署架构]] · [[discourse_docker]] · [[Pups模板系统]]
- 上游：[[forum-reply-robot]] 通过 [[Discourse论坛API]] 与本流水线产出的部署交互
