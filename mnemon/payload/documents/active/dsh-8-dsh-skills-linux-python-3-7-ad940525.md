---
id: "ad940525-eaaf-4116-b606-1f173c1209a8"
title: "DSH 本机技能适配与验证记录（8 个技能装入 ~/.dsh/skills，Linux / Python 3.7）"
description: "把 8 个中文技能改造为 DSH 可用形态的适配规则、环境依赖修法、实测结果与已知限制（含公文版式差异、PDF 导出缺口）"
status: "active"
created_at: "2026-11-13T02:05:14.112Z"
updated_at: "2026-11-13T02:05:14.112Z"
content_hash: "398cebc8de5134a6a78e1a3d51c4dca871ac7fa312ac149096b9f081d47280c0"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-ed0fac88-d764-44e7-b2e7-1c3b5837d05b"
memory_body_ids:
  []
---

## 背景与落点

本机（Linux，Python 3.7.3，无 pip，arm64）把 8 个技能装入**用户级**目录 `~/.dsh/skills/`，装完即在 DSH 技能目录（catalog）可见，无需重启。完整清单与逐项改动另见 `~/.dsh/skills/README.md`。此前的灵犀→DSH 技能迁移见文档 `026927a6-05a3-5920-8ccc-0c32001b6dcf`（不同机器、装到 `~/.agents/skills/`）；本次是本机重做并修正适配问题，两者不要混用路径。

## 通用适配规则（再装新技能可复用）

1. **目录名必须是 kebab-case 英文**：中文名技能（公文写作、女娲造人、微信读书）改名为 `gongwen-writing`、`nuwa-skill-forge`、`weread`；nuwa 模板里加了 kebab 命名硬约束。
2. **frontmatter description ≤ 500 字符**：DSH catalog 的 `catalogDescriptionMaxLength` 默认 500，超出即静默截断。`gongwen-writing` 由 538 字压到 324 字。
3. **硬编码路径改为 `$HOME/.dsh/skills/...`**：原为 `/home/lingxi/...`，换机即失效。
4. **工具名换成本机名**：`WebSearch/WebFetch` → `web_search/web_fetch`；`AskUserQuestion` → `ask_user_question`；示例文件批量替换（27 处）。
5. **去掉外部平台强依赖**：`literature-distiller` 原本强依赖钉钉 `dws` 建在线文档，改为写 `outputs/文献速览-*.md` + `present`，可选同步 WPS；`bilibili-summary` 输出从 `~/.qwenworkcn/...` 改到工作区 `outputs/`。
6. **Python 3.7 语法兼容**：Py3.9 的 `tuple[bool, str]` 注解在 3.7 直接 `TypeError: 'type' object is not subscriptable`，脚本头部加 `from __future__ import annotations`（`nuwa-skill-forge` 的 `quality_check.py`、`merge_research.py`）。
7. **版本门槛降级**：`gov-report-writing/preflight_check.py` 的 `MIN_PYTHON=(3,9)` 保留但把"3.9 以下"由 FAIL 降为 WARN——3.7 实测全部脚本可跑。
8. **CRLF 换行必须转 LF**：5 个 `.sh/.py` 为 CRLF，bash 报 `语法错误: 未预期的文件结尾`（`download_subtitles.sh` 等），转换后全部通过。

## 环境补齐（本机特有问题）

- 没有 pip，手工安装到 `~/.local/lib/python3.7/site-packages`：`python-docx 1.1.2` + `lxml 4.9.4` + `typing_extensions 4.7.1`。
- **本机是 arm64**：先装 x86_64 wheel 会报 `cannot open shared object file`，必须换 aarch64 wheel。这是最容易复发的坑。
- 自检：`python3 -c "import docx; docx.Document().save('/tmp/t.docx')"`。

## 实测结果

- `gongwen-writing`：`build_report.py` 生成 docx，`check_format.py` 校验 **PASS 15 / FAIL 0**；用环境变量 `GONGWEN_FONT_TITLE/BODY/H1`（方正小标宋简体 / 方正仿宋_GBK / 黑体）与 `GONGWEN_LINE_BODY`（如 29 磅）覆盖后重跑同样全过。默认值是仿宋_GB2312 / 28 磅。
- `nuwa-skill-forge`：`quality_check.py` 5/6 通过（唯"诚实边界" 0 条 <3 条）；`merge_research.py` 正常输出六维汇总。
- `weread`：网关可达。无 Key 返回 `{"errcode":-2010,"errmsg":"用户不存在"}`，说明只差 `WEREAD_API_KEY`（需导出到启动 dsh 的进程，可用 `/_list` 自检）。
- 其余：`humanities-thesis`、`writing-humanities` 只需适配声明（补 DeepSeek Harness），`writing-humanities` 无需改动。

## 已知限制（不要误判为故障）

1. **无法直接出 PDF**：本机没有 LibreOffice，`pdf_export.py` 的 WPS 通道在 Linux 下无法 headless 转换（`detect_wps()` 仅在 Windows 走 COM，Linux 返回 None）。需要 PDF 时用 WPS 桌面版打开 docx 另存。
2. **两个公文技能的版式规则不同**：`gongwen-writing` 是报告版式（页边距 3.3/3.1 cm、行距 28 磅）；`gov-report-writing` 严格按 GB/T 9704-2012 校验（3.7/3.5 cm、页码单右双左）。用后者校验前者产物必然报"页边距不符、页码未设对齐"，得分约 73%，属预期，**不要据此改前者默认值**。
3. `nuwa-skill-forge/examples/` 自带 12 个现成人物视角技能（芒格、乔布斯、费曼、Karpathy、张一鸣、Naval、Paul Graham、Ilya、Trump、MrBeast、孙宇晨等），目前仅示例数据、未安装；要启用需另行注册到 `~/.dsh/skills/`。
