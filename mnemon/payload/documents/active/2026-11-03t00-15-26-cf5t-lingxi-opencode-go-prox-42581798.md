---
id: "42581798-25d0-5d14-b373-39a4fa080dda"
title: "会话纪要｜在灵犀专业版接入 OpenCode Go 订阅 API（本机中转方案）"
description: "用户目标：把 OpenCode Go 订阅 API 接入灵犀专业版。灵犀「自定义模型」无法发送上游强制要求的 `x-opencode-session` 请求头（直连报 `400 MissingSessionID`），因此采用本机中转方案：本地代理监听 `127.0.0.1:8787`，补齐请求头后转发到 `https://opencode.ai/inference/go/openai/v1`。用户的主要使用场景是公文/文稿改写。"
status: "active"
created_at: "2026-11-11T23:47:04.000Z"
updated_at: "2026-11-11T23:47:04.000Z"
content_hash: "b7b0407f62c89eb75b13630be0322bd19ec616bd3ce5cbb64a78201e49fce0e9"
source_paths:
  - "/Users/wangxiao/Library/Application Support/WPS 灵犀/app-server-data/accounts/1434329754/memories/rollout_summaries/2026-11-03T00-15-26-cF5T-lingxi_opencode_go_proxy_integration.md"
session_ids:
  []
memory_body_ids:
  []
---

session_id: 12060748094767275
watermark_message_id: 772370235536704183
updated_at: 2026-11-02T08:03:34Z
rollout_path: /Users/wangxiao/Library/Application Support/WPS 灵犀/app-server-data/state/accounts/1434329754/sessions/12060748094767275/rollout.jsonl
cwd: /Users/wangxiao/Documents/lingxi-claw/20261101-08-06-50-780

# 在灵犀专业版接入 OpenCode Go 订阅 API（本机中转方案）

- 用户目标：把 OpenCode Go 订阅 API 接入灵犀专业版。灵犀「自定义模型」无法发送上游强制要求的 `x-opencode-session` 请求头（直连报 `400 MissingSessionID`），因此采用本机中转方案：本地代理监听 `127.0.0.1:8787`，补齐请求头后转发到 `https://opencode.ai/inference/go/openai/v1`。用户的主要使用场景是公文/文稿改写。
- 助手报告的最终状态：launchd 常驻服务 `com.wangxiao.opencodego-proxy` 已运行（开机自启、崩溃自拉起），端到端调用已实测打通。脚本位于 `/Users/wangxiao/Documents/lingxi-claw/20261101-08-06-50-780/opencode-go-proxy/`（含 `proxy.py`、`uninstall.sh`、`README.md` 及评测脚本），API Key 存于 `~/.config/opencode-go/api_key`（权限 600；Key 本身不入档），日志在 `~/Library/Logs/opencodego-proxy.err.log`。灵犀内配置：提供商「自定义」、接口地址 `http://127.0.0.1:8787/v1`、API Key 填 `local`、模型名称按实际填写。换 Key 时只改 Key 文件后执行 `launchctl kickstart -k gui/$(id -u)/com.wangxiao.opencodego-proxy`。
- 用户决策演变：最初只订阅一个月且不续费，曾要求建 30 天后的自动清理定时任务（灵犀任务 ID `1648ffe2-217a-4b93-a7d0-a0e87c69562a`，原定 2026-12-01 08:30 一次性执行 `uninstall.sh`）；之后用户开启自动续费并自行停用了该定时任务，中转转为长期使用。用户明确表示禁用的定时任务保留在列表中即可，需要改动或删除中转服务时会再通知；随时可手动运行 `uninstall.sh` 彻底停用。
- 用户验收状态：用户确认除 gemini-4-argon 外其他模型添加正常，并表示整体体验不错。gemini-4-argon 曾报 `Upstream request failed: Endpoint is unavailable.`，助手诊断为上游瞬时 503，已给代理加 5xx 退避重试并多次复核成功；该通道仍偶发不稳定，且重试会掩盖偶发失败。用户未反馈重新添加 gemini-4-argon 后的结果。
- 模型选型结论（助手实测，用户指出初版覆盖不全后补测了全部 28 个模型）：忽略速度后按质量排序 `longcat-2.0` 居首，`claude-haiku-5-5` 适合校对润色，`glm-5.3-flash` 为日常主力且保真度最高。已知坑：gpt-5.6-luna、gpt-6-luna、muse-spark、beam-free 因地区限制 403 不可用；glm-5.3、glm-5.2、mimo-v2.6-pro/flash、hy3、hy4-preview 等推理模型会因思维链耗尽默认输出上限而空回复（需把输出上限开到约 1.6 万以上）；kimi-k2.7-code、kimi-k3.1-pro 仅接受 `temperature=1`，代理已自动改写重试。原始评测数据在 `/tmp/bench_all.json`（临时位置），评测脚本在上述 proxy 目录。
- 性能（助手实测）：空闲 RSS 约 22.5 MB、20 并发峰值约 37 MB、额外延迟约 0.13 s；已修复 `ThreadingHTTPServer` backlog 默认过小导致并发失败的问题。助手提醒的唯一脆弱点是上游接口路径若变更需改 `proxy.py` 顶部常量。
