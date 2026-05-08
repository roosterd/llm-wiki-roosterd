---
title: Discourse Jenkins构建流水线
category: concept
tags:
  - jenkins
  - ci-cd
  - discourse
  - 自动化构建
summary: Jenkins自动化构建Discourse论坛镜像的流水线，包含配置注入、插件安装、容器启动等步骤。
sources:
  - /home/xwj/文档/基础设施/llm-wiki/opensourceways/discourse/discourse_config/jenkins/discourse_build.sh
provenance:
  extracted: 0.90
  inferred: 0.10
  ambiguous: 0.0
---

# Discourse Jenkins构建流水线

Jenkins自动化构建Discourse Docker镜像的脚本流程。

## 构建脚本

`discourse_build.sh` 参数：

```bash
./discourse_build.sh <workspace> <base_image> <maxmind_key> \
  <pg_user> <pg_pass> <github_user> <github_pass> \
  <developer_emails> <redis_password>
```

| 参数 | 用途 |
|---|---|
| workspace | 工作目录路径 |
| base_image | Discourse基础镜像版本 |
| maxmind_key | MaxMind地理位置API密钥 |
| pg_user/pass | PostgreSQL认证信息 |
| github_user/pass | GitHub私有插件访问 |
| developer_emails | 管理员邮箱列表 |
| redis_password | Redis认证密码 |

## 构建流程

### 1. 镜像版本更新

```bash
sed -i "s|image=\"discourse/base:...\"|$IMAGE_VERSION|" ./launcher
```

### 2. 配置注入

```bash
sed -i "s|DISCOURSE_DB_USERNAME:.*|DISCOURSE_DB_USERNAME: $POSTGRE_USER|" ./web_only.yml
sed -i "s|DISCOURSE_DB_HOST:.*|DISCOURSE_DB_HOST: 192.168.1.38|" ./web_only.yml
sed -i "s|GIT_USERNAME|$DISCOURSE_GITHUB_USER|" ./web_only.yml
```

动态注入敏感配置参数。

### 3. Redis容器启动

```bash
docker pull swr.cn-north-4.myhuaweicloud.com/opensourceway/discourse/redis:7.0.5
docker run -d --restart=always -p 6379:6379 \
  --name discourse-redis \
  redis-server --protected-mode no
```

### 4. 容器Bootstrap

```bash
./launcher bootstrap web_only
```

根据配置初始化Web容器。

## 网络配置

固定内部网络地址：
- PostgreSQL: `192.168.1.38`
- Redis: `192.168.1.37`

## 本地构建脚本

`build_local.sh` 用于本地开发测试构建。

## 相关

- [[projects/discourse]]
- [[concepts/discourse-docker-deployment]]
- [[concepts/jenkins-automation]]