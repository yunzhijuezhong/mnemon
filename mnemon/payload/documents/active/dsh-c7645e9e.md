---
id: "c7645e9e-a08b-4c5d-93dc-a5e60499b9c9"
title: "DSH「深度求索中，用时」实时计时器原理与不准原因"
description: "DSH Web 界面 live run clock（deepDivingFor 计时）的实现机制、时间戳来源与显示偏差的五个根因，附源码位置"
status: "active"
created_at: "2026-11-12T01:08:04.381Z"
updated_at: "2026-11-12T01:08:04.381Z"
content_hash: "19c704bb25ee4067aeb93cdfcfcf09ed2a6138062331fa10ac8a64b8b841b33e"
source_paths:
  - "lib/client.js"
session_ids:
  - "mnemon-run-v1-122d6d43-e43d-467a-b541-2895b16c273b"
memory_body_ids:
  []
---

# DSH「深度求索中，用时」实时计时器原理与不准原因

对本机 DSH 界面源码（`@deepseek-ai/dsh-client-ui-chat`）的调查结论（2026-11-12）。源码位于安装目录 `node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-client-ui-chat/lib/client.js`（安装前缀 `/home/lcy/.config/nvm/versions/node/v24.22.2/lib/node_modules/@deepseek-ai/dsh/`）。

## 计时原理

- 显示值 = 浏览器 `Date.now()` − 回合开始时间戳；每 1 秒刷新一次（`LIVE_RUN_CLOCK_INTERVAL_MS = 1000`，`message-chrome.d.ts:7`）。
- 回合开始时间取自会话事件 `turn/start` 的 `time` 字段——**主机侧**写入日志时的 Unix 毫秒时间戳（`dsh-session/lib/types/types.d.ts`，`SessionEvent.time`）。取值逻辑见 `client.js:6450`（open turn 取 `turn.start?.time`）。
- 核心渲染在 `client.js:6402`：`t("chat.deepDivingFor", { duration: formatRunDuration(Math.max(1e3, now - startTime), t)… })`；文案 key 在 `client.js:6617-6618`（中英日西法德俄葡等多语言）。`startTime === undefined` 时只显示「深度求索中」不带计时。
- 回合**结束后**的总时长改用 `turn.end.time − turn.start.time`（`client.js:8695`），两端都是主机时间戳，准确。

## 显示不准的五个根因（按影响大小）

1. **双时钟相减**：起点是主机时钟（服务端写入 `turn/start.time`），"现在"是浏览器所在设备的 `Date.now()`。两设备时钟偏差会让实时数字恒定偏大/偏小；从局域网另一台设备访问 Web GUI 时最明显。
2. **计时范围 ≠ 深度求索本身**：从整个回合开始（`turn/start`）起算，包含工具执行、搜索、子智能体、网络往返等全部墙钟时间，仅文案叫「深度求索中」。
3. **暂停冻结后跳变**：`paused`（断连/重连中）或 `holding`（回合开着但会话未在跑，如等待审批/用户输入）时定时器停走，恢复瞬间跳到真实值——「数字不动然后突然跳一大格」是设计行为（`RunningStatus` 组件 props：`startTime, paused, holding`）。
4. **后台标签页节流**：浏览器对隐藏标签页的 `setInterval` 限频，切走后秒数卡住、切回时大步跳动。
5. **取整下限**：按整秒向下取整，且最少显示 1 秒（`Math.max(1e3, …)`）。

## 结论

实时跳动秒数受「双时钟偏差 + 等待冻结 + 后台节流」影响，只宜看大概；准确耗时以回合结束后的统计（`turn.end − turn.start`）为准。
