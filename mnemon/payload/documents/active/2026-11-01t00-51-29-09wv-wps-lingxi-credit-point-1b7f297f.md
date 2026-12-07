---
id: "1b7f297f-bc22-5902-bba2-63f8b973ee3d"
title: "会话纪要｜WPS 灵犀智点消耗排查"
description: "用户要查明 10 月 29 日哪些任务的智点消耗超过 300（其中一单 656、一单 1995），以及各自使用的模型。"
status: "active"
created_at: "2026-11-11T23:47:04.000Z"
updated_at: "2026-11-11T23:47:04.000Z"
content_hash: "3e0d6b789cb34bfb9a99668c9767ad1af40b308c1d55af5e35cab6ae9ddeb02b"
source_paths:
  - "/Users/wangxiao/Library/Application Support/WPS 灵犀/app-server-data/accounts/1434329754/memories/rollout_summaries/2026-11-01T00-51-29-09wV-wps_lingxi_credit_points_consumption_analysis.md"
session_ids:
  []
memory_body_ids:
  []
---

session_id: 12045169910153448
watermark_message_id: 771567961096848055
updated_at: 2026-10-31T02:55:36Z
rollout_path: /Users/wangxiao/Library/Application Support/WPS 灵犀/app-server-data/state/accounts/1434329754/sessions/12045169910153448/rollout.jsonl
cwd: /Users/wangxiao/Documents/lingxi-claw/20261029-14-05-06-077

# WPS 灵犀智点消耗排查
- 用户要查明 10 月 29 日哪些任务的智点消耗超过 300（其中一单 656、一单 1995），以及各自使用的模型。
- 用户在排查中给出的关键事实：qwen 倍率 0.8x、kimi 1.10x；自定义模型不走开放传神 OpenCSG 网关；自定义模型不消耗 WPS 灵犀智点（计费只涉及内置模型）。
- 助手最终报告（基于本地会话日志的估算）：1995 智点对应 10-29 19:34 发起的「社科普及周总结报告」任务（起草+压减+主办部室意见，会话 12046463740149988，qwen3.8_max，94 次工具调用、约 1156 万 token）；三个超 300 的单子估算为 qwen3.8_max ≈1250、deepseek-v4.1-flash ≈656、kimi-k3.1-pro ≈437，据此推出粗略换算约 2.16 智点/万 token。当天中午的高消耗来自同一写作任务并行分发给多个内置模型的比稿批次。
- 助手从 `claw_custom_model_configs` 读出 3 个自定义模型：`mudef31phfpbga` = 小米 MiMo V2.6 Pro（api.xiaomimimo.com）、`muots1fef9ns8c` = 商汤日日新托管的 DeepSeek Flash、`mv3g2pudw5ewok` 的完整模型名未能还原。
- 助手曾两次误判（656 归 qwen、1995 归走 OpenCSG 的自定义模型），均按用户纠正更正为上述最终结论；记录中无用户对最终归属的验收。
- 关键歧义：智点精确扣费明细在 WPS 服务端，本地数字均为估算，需在客户端「设置 → 智点详情」核对；助手曾提示某 10-29 会话记录中明文出现过 OpenCSG access token 并建议轮换（用户否认自定义模型走该网关，该提示相关性存疑）。
