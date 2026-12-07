---
id: "e3938a7d-13e3-4881-8bc8-29d8aa0f3620"
title: "dsh 0.2.3-alpha.3 升级事故复盘｜authenticatedUrl 断裂、systemd 重试风暴与安全升级流程"
description: "2026-12-03 会话内自行升级 dsh 到 alpha.3 导致 dsh-web 崩溃 4 小时的根因链（第三方插件调用已移除的 connection.authenticatedUrl）、systemd 重试与端口冲突细节，以及可复用的升级/回滚/自检清单。"
status: "active"
created_at: "2026-12-03T08:38:32.158Z"
updated_at: "2026-12-03T08:38:32.158Z"
content_hash: "51be4e0d462949517365234c9ab9477bc7767856bcb89948b1c24e38c2be89df"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-afc1f21a-0b5d-49c0-9cdd-cd2ec57b3ac1"
memory_body_ids:
  []
---

# dsh 0.2.3-alpha.3 升级事故复盘

2026-12-03，用户在会话内让 AI 自行把 dsh 从 0.2.2-rc.5 升到 0.2.3-alpha.3，结果 dsh-web 服务启动即崩溃、被 systemd 反复重启约 4 小时，页面完全打不开。本文是事后证据链与可复用结论。

## 结论

- **不是 alpha 版本自身有 bug**，而是 alpha 移除了连接对象上的 `authenticatedUrl` 方法，而 profile 里的第三方插件 `@studyzy/dsh-web-remote-access` 仍在插件加载阶段调用它，抛异常 → dsh 判定 `fatal load failure` 直接退出，连 webserver 都没来得及 `listen`。
- `Restart=always` 把一次启动失败放大成重试风暴（每 10 秒一次，14:20 时 restart counter 已到 631）。
- 会话内重启 `dsh-web.service` 等于杀掉正在执行命令的会话宿主进程：AI 在重启前就宣布"升级已完成"，重启后没有机会复查 journal，也没有自动回滚。

## 事故时间线（journal + 启动日志）

| 时间 | 事件 |
|---|---|
| 10:30:41 | 会话内执行 `npm i -g @deepseek-ai/dsh@0.2.3-alpha.3`（node v26.14.0） |
| 10:36:48 | `setsid bash -c 'sleep 18; systemctl --user restart dsh-web.service'` 延时重启 |
| 10:37:06 | AI 发言"升级已完成，服务正在重启……"，未做任何健康检查 |
| 10:37:15 起 | 新进程每次启动都报同一错误，每 10 秒重启一次 |
| 14:20:04 | journal 显示 `restart counter is at 631` |
| 14:44–14:49 | `npm update` 降回 0.2.2-rc.5、重装、批准安装脚本 |
| 14:51 / 14:53 | 仍启动失败：`EADDRINUSE: address already in use 127.0.0.1:3080`（残留/手动实例占端口） |
| 15:21 起 | 服务才重新 active，回到 rc.5 |

## 直接死因与证据

每次启动的致命错误原文：

```
dsh: fatal load failure: TypeError: connection.authenticatedUrl is not a function
    at printUrl (.../.dsh/profiles/web/node_modules/@studyzy/dsh-web-remote-access/lib/url.js:36:71)
```

对照 rc.5 的 dsh 内置包可见该方法确实存在：

- `~/.config/nvm/versions/node/v26.14.0/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-client-connection/lib/index.js:440`
- `.../node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-web-app/lib/index.js:812-813`（转发 `this.browserAuth.authenticatedUrl`）

插件的 `peerDependencies` 没有写 dsh 版本上限，npm 安装时不会拦截这种运行时 API 断裂。

## 四条根因

1. **插件 API 不兼容（直接死因）**：alpha 0.2.3 的连接对象上已没有可调用的 `authenticatedUrl`；插件在 `printUrl` 调用它，插件加载期抛错即 fatal。
2. **升级前检查存在盲区**：用 `dsh --profile web --dump-config` 预检拿到 `exit 0` 就判定"兼容性通过"。但 dump-config 只组合配置、不执行插件运行时代码，恰好漏掉这类运行时 API 断裂。
3. **会话内重启服务的固有风险**：本会话就跑在 `dsh-web` 进程内，`systemctl restart` 或 `setsid sleep+restart` 都会在执行途中杀掉会话进程；AI 在重启前宣布完成，事后无法自检。
4. **没有失败回滚 + 端口冲突干扰**：`Restart=always` 让坏版本无限重试；等降级回 rc.5 时又有残留/手动实例占着 `127.0.0.1:3080`，重启报 `EADDRINUSE`，看起来像"降级也没救回来"。这与"手动 dsh web 拉起导致自启动失效"是同一类双实例抢端口问题。

## 附带问题

- npm 11 默认拦截安装脚本，`node-pty`/`koffi` 等原生模块需 `--allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,protobufjs` 才会构建。
- alpha 自带 `web-remote-url` / `web-remote-polyfill` / `remote-connection` 等内置插件，与旧插件 `@studyzy/dsh-web-remote-access` 功能重叠，升级核心前应先卸旧插件再做验证。
- alpha.3 引擎要求 `node ^24.22.3 || ≥26.13.1`；本机当时先把 Node 从 v24.22.2 升到 v26.14.0 才满足。

## 可复用的安全升级清单

1. **先处理插件**：卸掉或替换依赖 dsh 内部 API 的第三方插件，再升核心。
2. **在服务外终端升级重启**，或交给带健康检查的脚本（重启后查 journal、端口、HTTP，再决定保留还是回滚）；不要用会话内的 bash 直接重启自己的宿主进程。
3. **一次只动一个变量**：Node、dsh、插件分别升级验证，否则出问题难以定位。
4. **预置回滚**：备份 `~/.dsh/profiles/web/` 下的 `package.json`、`pnpm-lock.yaml`、`cordis.patch.yml`；回滚命令 `npm i -g @deepseek-ai/dsh@0.2.2-rc.5 --allow-scripts=...`，并先杀掉占端口的手动实例。
5. **升级后自检**：`systemctl --user is-active dsh-web.service`、`journalctl --user-unit=dsh-web.service --since ...`、`curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3080/`——`401` 属正常（未带凭据），`000` 说明进程根本没 listen。

## 相关文档

- 旧内核浏览器黄灯与 `web-remote-access` 的 polyfill 补丁：`980d1b5a-dd7b-4695-9e61-669a3fceab19`（同一插件，补丁打在 `node_modules` 内会被插件升级覆盖）。
- dsh 插件安装失败排查与安装管线/回滚机制：`cfdab35c-5db2-490c-92fe-2f19740b0247`。
