---
title: Pups模板系统
category: concept
tags: [tech/pups, tech/docker, system/configuration]
sources:
  - opensourceways/discourse/discourse_docker/README.md
  - opensourceways/discourse/discourse_docker/samples/web_only.yml
  - opensourceways/discourse/discourse_config/containers/web_only.yml
  - opensourceways/discourse/discourse_config/templates/web.ssl.template.yml
created: 2026-05-07
updated: 2026-05-07
summary: Pups 是 Discourse 生态的轻量容器配置工具（YAML + 命令式步骤），launcher 用它把 web_only.yml 烘焙成镜像；支持模板组合、环境变量、run/hooks 步骤。
provenance:
  extracted: 0.75
  inferred: 0.25
  ambiguous: 0.0
---

# Pups 模板系统

[Pups](https://github.com/discourse/pups) 是 Discourse 团队维护的一个 Ruby 小工具，用来在 bootstrap 阶段执行 YAML 定义的命令式步骤。它不如 Ansible/Puppet 庞大——只是"受限 DSL"级别。

## 在本仓库的角色

[[discourse_docker]] 的 `launcher bootstrap <config>` 执行的流程大致是：

```
1. 读 containers/<config>.yml
2. 解析 templates: 列表，顺序 merge
3. 把所有 env:/params: 注入
4. 运行一个临时容器，在里面 pups 执行合并后的 run: / hooks:
5. docker commit 产出 local_discourse/<config>:latest
```

## YAML 语法要素

### templates（可组合）

```yaml
templates:
  - "templates/web.template.yml"
  - "templates/web.ratelimited.template.yml"
  - "templates/web.ssl.template.yml"
```

列出的模板按顺序被合并进当前 config。每个模板也是 YAML，可有自己的 `run:`、`env:`、`params:`、`hooks:`。

### params

```yaml
params:
  version: v2026.2.1
```

用 `$version` 或 `{{version}}` 在后续步骤里引用。`{{config}}` 是内建变量——config 名字。

### env

```yaml
env:
  DISCOURSE_DB_HOST: 192.168.1.38
  UNICORN_WORKERS: 2
```

env 会在 `docker run` 时传入 `-e KEY=VAL`，也能在模板步骤里用 `$KEY` 读到。

### hooks

```yaml
hooks:
  after_code:
    - exec:
        cd: $home/plugins
        cmd:
          - git clone https://github.com/discourse/docker_manager.git
```

生命周期点名（`before_code` / `after_code` 等）由 Discourse 的 pups 模板定义。opensourceways 用 `after_code` 的方式在"代码拉下来之后，bootstrap 结束前"clone 3 个 plugin。

### run 步骤

两种主要动作类型：

```yaml
run:
  - exec: some-shell-command              # 单行 exec
  - exec:
      cd: /var/www/discourse
      cmd:
        - sed -i '...' ...
        - bash -c "touch ..."
  - file:
      path: "/etc/nginx/conf.d/...conf"
      contents: |
        listen 8080 ssl;
        http2 on;
        ...
  - file:
      hook: ssl                           # 带 hook 的 file：只在某模板启用时写
      path: "..."
      contents: |
        ...
```

`file` 动作是 pups 的一个核心价值——可以直接在 YAML 里嵌入 nginx/rsyslog/其他配置文件，然后在 bootstrap 时生成到容器内。

## opensourceways 的使用方式

[[discourse_config_镜像加固|discourse_config/containers/web_only.yml]] 的 hook 加了两段 nginx 配置：

```
/etc/nginx/conf.d/outlets/before-server/20-redirect-http-to-https.conf
    （清空，不做 80→443 重定向 —— 由外部反代处理）

/etc/nginx/conf.d/outlets/server/20-https.conf
    （listen 8080 ssl; TLSv1.2+; 自签 cert）

/etc/nginx/conf.d/outlets/server/40-proxy.conf
    （/api-dsapi/ 和 /api-dsapi-test/ 反代到 dsapi 服务）
```

这种**把 nginx 片段写进 yml** 的做法让部署配置和应用配置同住一个仓，改一次就能重新 bootstrap。

## 模板组合的陷阱

`web_only.yml` 里：

```yaml
templates:
  - "templates/web.template.yml"
  - "templates/web.ratelimited.template.yml"
  - "templates/web.ssl.template.yml"
```

而注释里还写：

```
## Uncomment these two lines if you wish to add Lets Encrypt (https)
  #- "templates/web.ssl.template.yml"
  #- "templates/web.letsencrypt.ssl.template.yml"
```

于是 ssl 模板被**启用了一次（非注释）+ 重复出现被注释**。读起来让人困惑。^[ambiguous] 也许作者本来想删 web.ssl 那行注释，没删干净。

## `$$ENV_X` 与 `$X` 的区别

`web.ssl.template.yml` 里：

```
return 301 https://$$ENV_DISCOURSE_HOSTNAME$request_uri;
```

两个 `$$` 会被 pups 转义成单个 `$`，最终写到 nginx 配置里的就是 `$ENV_DISCOURSE_HOSTNAME`——这是 nginx 自己解析的环境变量引用；`$request_uri` 则是 nginx 内置变量。^[inferred] 这是 pups 与 nginx 两种语法共存时的转义惯例。

## 参考

- [Pups GitHub](https://github.com/discourse/pups)
- [[discourse_docker]] · [[Discourse部署架构]]
