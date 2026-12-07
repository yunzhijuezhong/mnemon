---
id: "980d1b5a-dd7b-4695-9e61-669a3fceab19"
title: "dsh web 旧内核浏览器黄灯排查与 polyfill 补丁｜信创机 UOS/飞腾/360"
description: "信创机 360 浏览器 dsh web 黄灯\"连接不上\"的根因（连接层需 Chrome 116+/119+，UI 仅需 85+）、新 API 依赖清单、polyfill.js 垫片补丁与客户端兜底排查手册。"
status: "active"
created_at: "2026-11-24T08:18:44.909Z"
updated_at: "2026-11-24T08:18:44.909Z"
content_hash: "5662beee6d95b7a6adca78f44a837be34304a8d4bd5a5fa429b871250b2c3efc"
source_paths:
  - "dshweb-debug"
session_ids:
  - "mnemon-review-v1-a1755a05-5d1f-4572-a19e-b97951d76f21"
memory_body_ids:
  []
---

# dsh web 旧内核浏览器"连接不上"黄灯：根因、补丁与排查手册

2026-11-24 排查结论。问题客户端：信创机 UOS arm64 / 飞腾 / 360 安全浏览器（Chromium 内核约 86–108）。服务端语境：`~/.dsh/profiles/web`（`dsh-web.service`）。紧凑运维备忘另见 MEMORY.md（补丁位置与升级覆盖提醒），本文保存证据链与操作细节。

## 症状与根因

- 症状：UI 页面正常渲染，左下角连接指示灯常亮黄色"连接不上"。
- 黄灯含义：事件流未建立。`useConnectionState` 的 connecting/disconnected 状态在 ConnectionIndicator 均渲染黄色，与页面加载无关。
- 服务端侧验证全部正常：页面鉴权 401/303/200 行为正确；`/api/remote.mux` WebSocket 带 cookie 握手返回 `101 Switching Protocols`。
- 根因：连接层直接调用新 Web API，旧内核在事件流建立前即抛 `TypeError`，永久重连 → 黄灯常亮：
  - `dsh-api-gateway/src/client/remote-events.ts:128` 使用 `AbortSignal.any([...])`（**Chrome 116+**）；
  - `stream-client.ts:191` 使用 `Promise.withResolvers()`（**Chrome 119+**）。
- UI 页面本身仅需 Chrome 85+ 语法（`??=`）即可显示——故典型组合是"UI 正常但连接永远失败"，正是旧内核 360 浏览器的表现。

## dsh web 客户端新 API 依赖清单（预编译 bundle 实测扫描）

完整结构化副本在工作区 `dshweb-debug/`。要点（API｜Chrome 起始｜分布）：

| API | Chrome | 分布（client bundles） |
|---|---|---|
| AbortSignal.any | 116+ | 14 文件（dsh-api-gateway/client.browser.js、client.node.js 等） |
| Promise.withResolvers | 119+ | 13 文件（dsh-api-gateway、dsh-api-session-controller、dsh-api-terminal-controller 等） |
| Object.hasOwn | 93+ | 35 文件（dsh-api-session-controller/client.js ×18 等） |
| .at(-1) | 92+ | 24 文件 |
| findLast(Index) | 97+ | 5 文件（chat、conversation、documentpreview 等） |
| toSorted / toReversed | 110+ | 4 / 3 文件（schedule、model-selection、forge 等） |
| structuredClone | 98+ | 3 文件（settings、documentpreview/client.pdf.js） |
| AbortSignal.timeout | 103+ | 1 文件（liveshare） |
| Intl.Segmenter | 87+ | 3 文件 |
| replaceAll | 85+ | 14 文件 |

源码（jsx）扫描另见 `queueMicrotask`/`ResizeObserver`/`navigator.clipboard`/`Promise.allSettled`/`Promise.any` 等；整体语法门槛约 Chrome 85（`??=`）。另注意 `client.js` 里 `AbortSignal.any`（remote-events 泵逻辑 `pumpEvents` 中 `AbortSignal.any([signal, failed.signal])`）与 `for await` 异步迭代——都依赖较新内核。

## 修复：polyfill 垫片（已实施）

- 修改文件：`~/.dsh/profiles/web/node_modules/@studyzy/dsh-web-remote-access/lib/polyfill.js` 的 `POLYFILL_SCRIPT`，经 `server.tapIndex` 注入 `</head>` 之前，先于所有客户端脚本执行。
- 原有垫片为 `crypto.randomUUID`（secure-context-only API，plain-HTTP 非回环地址上为 `undefined`，而 `crypto.getRandomValues` 可用；否则 RPC id/附件 id/WebSocket 就绪握手全挂）。
- 追加旧内核垫片（全部特性检测，现代浏览器无感知）：`AbortSignal.any` / `AbortSignal.timeout` / `Promise.withResolvers` / `Object.hasOwn` / `Array/String.at` / `findLast`/`findLastIndex` / `toSorted` / `toReversed` / `structuredClone`。
- 验证：模拟旧内核环境（删除上述 API）下 shim 单测全部通过（`ALL SHIM TESTS PASSED`，脚本 5671 bytes）；模块加载自检 `name = web-remote-polyfill` OK。
- 生效：`systemctl --user restart dsh-web.service`（断开当前网页约半分钟），客户端 `Ctrl+F5` 强刷。
- ⚠️ 补丁打在插件 `node_modules` 内，插件升级会覆盖，需重新打（备忘已入 MEMORY.md）。

## 客户端兜底排查手册（重启+强刷后仍黄灯）

1. 信创机 F12 → Console，红色报错发回分析。
2. Network 找 `remote.mux` WS 请求：`401` = cookie 被拦（把地址栏 URL 直接粘贴访问，避开聊天软件跳转的 SameSite=Strict 限制）；请求不出现/失败 = 代理或安全软件拦截 WebSocket；`101` 但仍黄 = 交回 Console 报错。
3. 地址栏 `about:version` 可查内核版本。
4. 兜底：换新内核浏览器（Chrome/Edge Linux arm64，或新版 360 极速模式），必然可连。

## 复用价值

- 旧内核兼容问题的定位路径：先验服务端 WS 握手（101）排除网络/token → 查连接层首个新 API 的 Chrome 门槛 → 对比客户端内核版本。
- 若未来报同类黄灯且 Console 显示其他 `TypeError: ... is not a function`，按同一方法给 POLYFILL_SCRIPT 增补对应垫片即可。
