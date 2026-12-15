---
id: "cfdab35c-5db2-490c-92fe-2f19740b0247"
title: "dsh 插件安装失败排查｜marketingdashboard 案例与安装管线机制"
description: "2026-11-24 GUI 安装 github:theBigGavin/marketingdashboard 失败的根因诊断，附 dsh 插件安装管线/回滚机制与排查入口，供后续插件安装排障复用。"
status: "active"
created_at: "2026-11-24T04:20:57.905Z"
updated_at: "2026-11-24T04:20:57.905Z"
content_hash: "75af0aa83e43ef5e7ac0cb12fa80491b312bd08e492dd60000e349f695dce371"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-49f17590-d7c3-462a-b284-bdf41383e13b"
memory_body_ids:
  []
---

# dsh 插件安装失败排查｜marketingdashboard 案例与安装管线机制

## 案例结论（2026-11-24）

- 用户经 GUI 安装 `github:theBigGavin/marketingdashboard`（包名 `my-app` 1.4.0）显示失败；诊断结论：**网络慢诱发收尾阶段失败 + 整体回滚，插件与命令本身无问题**。
- 证据链：
  - `operation-rW1TEm` 日志：pnpm 输出 `+ my-app 1.4.0`、`Done in 3m 25.5s`——①下载安装实际成功，但 GitHub 5.4MB 源码包仅约 48 KiB/s 拉了三分多钟。
  - 11:37 profile 的 package.json 无 `my-app`——插件管理器按设计回滚（`restoreFiles` 恢复 package.json 与 pnpm-lock.yaml），故界面显示失败、插件列表不可见。
  - 校验链完整模拟通过：bundleManifest（name=my-app version=1.4.0，dsh bundle patch `./cordis.patch.yml`）→ compatibility（无 unmet requirements）→ loadOverlayPatches（1 条 insert：`mcp-mrd` / `@deepseek-ai/dsh-mcp-client` / streamable-http / `https://mrd.hermes.cc.cd/mcp` / toolCallTimeoutMs 180000）。
  - CLI 重装成功（1m41s 命中缓存），登记激活后 5 个 `mcp__mrd__*` 工具（get_quotes / get_boards / get_futures / get_money_flow / get_news）实测可用（sh000001 上证指数验证）。mrd 端点连通正常（HTTP 200，总耗时 ~1.4s）。
- 具体报错文案只显示在浏览器，服务器日志无留存；失败步骤无法从日志定死（传输超时或其他），但方向明确。
- 后续建议：GUI 装 GitHub 插件"失败"先怀疑下载慢，直接重试或命令行 `dsh plugin --profile web add github:...`。

## dsh 插件安装管线与排障入口（可复用）

- 三段流程：①pnpm 下载安装 → ②校验（bundleManifest → 版本兼容 `unmetRequirements` → `loadOverlayPatches`）→ ③激活（登记 profile 并 publishAndReload 热加载）。失败发生在 ②③ 时会整体回滚 ① 的文件改动。
- 版本兼容规则：manifest 自带 `engines.dsh` 时单独决定；否则要求每个 `@deepseek-ai/dsh*` peer 满足运行时版本（workspace:^ / workspace:~ / workspace:* 视为当前运行时）。不兼容则预检直接拒绝并提示 `installation rejected: ... nothing was installed`，可 `dsh plugin allow-version` 做精确版本豁免。
- 超时：`idleTimeoutMs` 默认 600000ms（10 分钟，schema 定义于 dsh-plugin-manager `lib/types/index.js`）——pnpm 静默超过该时长会被终止（"dsh: pnpm printed nothing for ...ms and was terminated"）。大包慢下载期间 pnpm 有输出不触发此超时，但会拖长整体时长、增加收尾被打断的风险。
- 排查入口：各次安装/操作目录（`github-connection-*`、`operation-*`）带日志尾部与时间戳，位于 profile 目录（本机 `~/.dsh/profiles/web` 语境）；对照日志里的 `+ 包名 版本` / `Done in` 可区分"pnpm 阶段失败"还是"校验/激活阶段失败"。

## 另一独立失败（勿混淆）

- 同日 11:47 试装 `@v587d/capital-generation@2.30.0` 被预检拒绝：要求 `engines.dsh >=0.2.2-rc.5 <0.2.3-0`，本机运行时为 0.2.2-rc.1（用户策略"只跟 latest 稳定通道"，latest 即 0.2.2-rc.1），故暂时装不了。与 marketingdashboard 无关。
