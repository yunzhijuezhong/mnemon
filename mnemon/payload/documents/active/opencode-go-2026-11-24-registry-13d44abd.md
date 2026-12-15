---
id: "13d44abd-6d3f-49bb-8e0b-9af7444a8dc0"
title: "OpenCode Go 套餐模型额度与定价实测快照（2026-11-24 registry）"
description: "2026-11-24 实测 opencode Go 各模型月额度/单价/隐私标志全表、GLM-5.3 促销到期口径、限速结构与前五选型建议"
status: "active"
created_at: "2026-11-24T03:45:47.937Z"
updated_at: "2026-11-24T03:45:47.937Z"
content_hash: "b8bad5c49e26862565164516b3c689f9407e8b861900914e2653025dba23796c"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-d2f406d8-e4fb-4794-9065-6453ad209306"
memory_body_ids:
  []
---

# OpenCode Go 套餐模型额度与定价实测快照（2026-11-24 registry）

来源：2026-11-24 实测 `https://opencode.ai/inference/go/v1/models`（官方 models registry 接口）＋官方 Go 文档 `https://opencode.ai/docs/zh/go/`＋opencode 仓库 PR [#65570](https://github.com/anomalyco/opencode/pull/65570)（"docs: end GLM 5.3 Go promo note"）。官方注明额度可能随早期使用反馈调整，正式引用前应再核 Console 的 Go 页面。

关联文档：[在灵犀专业版接入 OpenCode Go 订阅 API（本机中转方案）](document:42581798-25d0-5d14-b373-39a4fa080dda)（接入方式与模型可用性坑）；多模型比稿工作法见 2907cf88、c2e7bd2b 两篇全委会报告记录。

## 一、额度口径（Go / Go Plus / Go Teams 三档）

- **所有付费模型共享一个额度池**；每模型标注的"$200"意为"整月只用该模型时可消耗的等值用量"，按各模型自身牌价折算，非专属美元。
- **限速结构**：5 小时窗口＝月额度 20%；周限 50%（周一 UTC 重置）；新计费周期重置月额度。
- **GLM-5.3 促销已到期**：2026-11-22 前为限时促销（论坛一度传 $500），PR #65570 确认到期，registry 恢复常态 $200/$400/$205（Go/Plus/Teams）。现看到的 $200 是常态值。

## 二、额度与单价全表（Go/Plus/Teams 等值美元；单价 $/M token 入/出）

| 模型 | Go | Plus | Teams | 入/出单价 | 上下文 | 备注 |
|---|---|---|---|---|---|---|
| glm-5.3 | 200 | 400 | 205 | 1.4 / 4.4 | 1M | 旗舰＋额度王 |
| deepseek-v4.1-flash | 100 | 200 | 105 | 0.15 / 0.6 | 1M | 大碗主力；峰谷 ×2 |
| longcat-2.5 | 60 | 240 | 65 | 0.3 / 1.2 | 1M | 中国托管，需 Global 区域 |
| hy4 | 60 | 240 | 65 | 0.834 / 2.501 | 1M | $60 档单价最贵 |
| hy3 | 60 | 240 | 65 | 0.14 / 0.58 | 256k | |
| qwen3.7-plus | 60 | 180 | 65 | 0.4 / 1.6 | 1M | |
| minimax-m3 | 60 | 180 | 65 | 0.3 / 1.2 | 1M | |
| kimi-k2.7-code | 60 | 180 | 65 | 0.95 / 4 | 262k | 偏代码 |
| glm-5.3-flash | 60 | 180 | 65 | 0.15 / 0.5 | 1M | |
| mimo-v2.6-flash | 60 | 120 | 65 | 0.14 / 0.28 | 1M | $60 档 token 量最大 |
| muse-spark-1.2/1.3-contributor | 60 | 120 | 65 | 0.1 / 0.2 | 1M | training:true，机关材料禁用 |
| hy4-preview | 30 | 120 | 35 | 0.834 / 2.501 | 1M | |
| gemini-4-argon | 30 | 120 | 35 | 2 / 10 | 1M | 非 ZDR |
| qwen3.8-flash | 30 | 90 | 35 | 0.15 / 0.47 | 1M | |
| minimax-m3.1-flash | 20 | 80 | 25 | 0.15 / 0.6 | 1M | |
| deepseek-v4-pro | 15 | 60 | 20 | 0.66 / 1.98 | 1M | 峰谷 ×2 |
| kimi-k3 / kimi-k3.1-pro | 15 | 60 | 20 | 3/15、2/10 | 1M | 额度低单价贵，偶尔第三票 |
| qwen4-max / qwen3.8-max | 15 | 60 | 20 | 1.5/4.5、2/6 | 1M | |
| mimo-v2.6-pro | 15 | 60 | 20 | 0.435 / 0.87 | 1M | |
| step-5-preview / grok-4.7 / gpt-6-luna(-decision) / gpt-5.6-luna / claude-haiku-5-5 等 | 15 | 60 | 20 | 各异 | — | grok/gpt/gemini/claude 非 ZDR（30-55 天保留） |
| jev-1.14 | 15 | 60 | 20 | 0.042 / 0 | 64k | limited_regions:true |
| 免费档 iceman-contributor-free / hy4-flash-free / beam-free 等 | 0 | — | — | 0 | — | iceman training:true；beam-free limited_regions |

（另有 embedding 类：text-embedding-3-small、qwen3-embedding-8b、gemini-embedding-2，$15/$60/$20 档。）

## 三、隐私与地域标志（2026-11-24 registry）

- **training:true（Contributor 档，用请求数据训练，机关材料禁用）**：muse-spark-1.2/1.3-contributor、iceman-contributor-free。Go 隐私默认屏蔽所有训练型付费端点，须 owner/admin 在 Settings › Privacy 手动开 "Allow paid endpoints that train on request data" 才可见。
- **limited_regions:true（受地域限制）**：muse-spark-1.2/1.3-contributor、beam-free、jev-1.14。文档仅对 beam-free 明确"不向中国（含港澳）等地提供"；Muse Spark（Meta 系）适用 Meta 地理使用政策，国家清单未公开，以 Console 实调为准。此限制与工作区 "Global" 托管区域开关是两套机制：Global 是为用中国托管的 DeepSeek/LongCat 而开，不会解锁 Muse Spark。
- **ZDR（0 天保留，机关材料可用）**：glm、deepseek、mimo、longcat、minimax、qwen、kimi 系等；非 ZDR：grok/gpt/gemini/claude 系（30-55 天数据保留）。

## 四、峰谷计价（DeepSeek 系独有）

deepseek-v4.1-flash、deepseek-v4-pro：工作日 UTC 01-04、06-10 点消耗 **×2**（＝北京时间白天 09-12、14-18 点翻倍）。国内白天用 DeepSeek 不划算，晚上/周末更省。MiMo/GLM 等无峰谷倍率。

## 五、选型结论（贴合多模型比稿/机关文稿场景，2026-11-24）

1. **glm-5.3**（$200）——旗舰比稿主力；
2. **deepseek-v4.1-flash**（$100）——量大主力，单价极低；
3. **glm-5.3-flash**（$60）——轻量快改、长文初稿；
4. **mimo-v2.6-flash**（$60）——$60 档等值 token 约为 LongCat 的 2-4 倍，量大环节优于 LongCat-2.5（后者并列候补）；
5. **deepseek-v4-pro**（$15）——旗舰比稿第三票（少量用）。

- hy4 不入前五：$60 档单价最贵（等值 token 仅 MiMo-Flash 约 1/6），公开评测少；实测中文文稿强可替换第 5 位比稿，量大环节勿用。
- kimi-k3.1-pro 被认为开源能力最强但单价 $2/$10、额度仅 $15，适合偶尔第三票。
- **$60 档同额度不同价**：额度按各模型牌价折算，单价越低 $60 换 token 越多（mimo-v2.6-flash ≈4.3亿入/2.1亿出；hy4 ≈0.72亿入/0.24亿出）。
- 调用格式 `opencode-go/glm-5.3`；用量查 Console 或 `/v1/usage` 接口三个仪表。

## 六、web_fetch 404 报错辨析（工具现象）

"DeepSeek API error (HTTP 404) …Fetch endpoint" 报错在目标网页本身 404 时也会出现，后半段端点提示是通用附言；仅当已知 URL 持续 404/全量失败才需检查插件 Web search 的 Fetch API base URL。抓页面宜"搜索拿真实链接→再抓"，勿猜路径。
