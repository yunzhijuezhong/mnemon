---
id: "185bf2ee-cc85-4a75-9265-d6a7d0d43ef5"
title: "红头报送件 md→docx 转换要点：母本版式参数、红线 shape 修复与报送质检清单"
description: "md2docx_ht.py 红头报送件转换的母本实测段落参数、红线 shape（mc:AlternateContent）修复与报送前质检清单，含 2026 乡村振兴总结交付实例"
status: "active"
created_at: "2026-11-24T01:38:08.969Z"
updated_at: "2026-11-24T01:38:08.969Z"
content_hash: "d13b247b753ffd391af38fb40dbc9d497e25ff82708a94ee4df814ee1461e4ab"
source_paths:
  - "xc/out/最终版/乡村振兴工作总结.md"
  - "xc/out/最终版/比稿说明.md"
  - "xc/out/最终版/2026年乡村振兴工作总结的报告（市社科联报送稿）.docx"
  - "xc/交付/乡村振兴总结_四稿与最终版.zip"
session_ids:
  - "mnemon-run-v1-eeffb6b7-4052-4239-b373-614d19ce456d"
memory_body_ids:
  []
---

# 红头报送件 md→docx 转换要点

2026-11-24 制作《市社科联关于2026年乡村振兴工作总结的报告》报送稿（xc 项目）时沉淀。生成器为 `md2docx_ht.py`（红头变体，zipfile 手拼 OOXML，无外部依赖；同目录 `redline_shape.xml`；脚本另存于 `rencai/tools/`），用途与红线基本参数见[2026年人才工作总结定稿：母本三三制改稿与两稿整合结论](document:1cac4b9f-0c22-492c-b311-1a62573a1352)的"版式复用要点"。本文补充该文档未覆盖的**逐类段落实测参数、红线 shape 修复过程与报送前质检清单**。母本为 2025 母本《市社科联2025年人才工作总结和2026年人才工作计划.docx》。

## 一、输入约定

- 用法：`python3 md2docx_ht.py in.md out.docx`。**首行 = 标题**，其余为正文；`<!-- ... -->` 注释行自动剔除（用于在 md 末尾标注 `<!-- 汉字数：N -->`，不进 docx）。
- 汉字数统计含标题行与落款（去主标题行另报一个数）；本类总结报告控制在 2500–3000 字。
- 落款识别：以 `ORG`（发文机关全称）开头的行与 `YYYY年M月` 日期行；联系人/数据说明行以 `（联系人`、`（文中数据` 开头。

## 二、母本实测版式参数（逐类段落）

| 段落类型 | 判定 | 字体/字号 | 对齐与缩进 | 行距（w:line exact） | 段前后 |
|---|---|---|---|---|---|
| 红头"江门市社会科学界联合会" | 固定 | 方正大标宋简体（全部字体位）加粗 FF0000，36pt（母本 rPr 原样） | 分散对齐，行距 auto 240 | — | — |
| 空行 P1（红头后） | 固定 | — | 居中 | 558 | — |
| 标题 | 首行 | 方正小标宋简体 22pt | 居中 | 558 | — |
| 空行 P4（标题后） | 固定 | — | — | 560 | — |
| 主送机关 | `xxx：` 结尾、≤12 字、非一级标题 | 方正仿宋_GBK 16pt | 顶格（both） | 580 | — |
| 一级标题 | `^[一二三四五六七八九十]+、` | 方正黑体_GBK 16pt | 首行缩进 2 字 | 580 | before/after 120，keepNext |
| 二级标题 | `^（[一二三四五六七八九十]+）` | 方正楷体_GBK 16pt | 首行缩进 2 字 | 580 | before/after 60，keepNext |
| 正文 | 其余 | 方正仿宋_GBK 16pt | firstLine 640／200 字符 | 580 | — |
| 落款单位/日期 | ORG 行、`YYYY年M月` 行 | 方正仿宋_GBK 16pt | 居中，前置 12 空格 + indent 627（firstLineChars 196） | 560 | — |
| 联系人/说明行 | `（联系人`、`（文中数据` | 方正仿宋_GBK 16pt | 左对齐缩进 2 字 | 560 | — |

- **标题断行规则**：标题超过 14 字且第 7 字后含"和"时，在"和"处切成两行居中；否则单行。
- **页面 sectPr**：A4 `11906×16838`，页边距上/下 1440、左/右 1800、header 851、footer 992，`docGrid type="lines" linePitch=312`。
- **styles**：默认 Times New Roman（ascii/hAnsi）+ 方正仿宋_GBK（eastAsia），sz 32（=16pt），默认行距 580 exact。中文弯引号须与西文分 run 并设 eastAsia 字体位，防止被渲染成直引号（同[经费划拨汇报要点](document:67f97f77-5ce1-40e2-8267-e77b9a80d23a)）。
- 母本正文行距 560/580 混用属原稿不严谨；若岗位规则要求统一，按 580 处理（见 1cac4b9f）。

## 三、红线 shape 修复（本次踩坑）

- 红头段 = 红头文字 runs + `SHAPE_RUN`（浮动红线）。`SHAPE_RUN` 从**脚本同目录 `redline_shape.xml`** 读入（不存在则为空串）；红线为"直接连接符"3pt FF0000、宽 5293360 EMU、posOffsetV 742950。
- **坑**：直接往段里塞普通 wps shape run，解包检查 `straightConnector: False`、`AlternateContent: False`、`红线宽 5293360: False`——红线实际不生效。必须使用 `mc:AlternateContent` 包裹的红线 shape（`redline_shape.xml` 现行版本即此结构），document 根节点需带 mc/wp/a/wps/v 命名空间。
- 修复后校验口径：`XML 全部解析通过 | straightConnector: False | AlternateContent: True | 红线宽5293360: True`（即"宽 5293360"的断言必须落在 AlternateContent 结构内）。两轮打包间脚本曾 "patched"：第一轮只验证"shape 存在"不足够，须验到宽度与 AlternateContent。

## 四、报送前质检清单（本次实例校验全过）

1. 解包 docx：所有 XML 部件解析通过；红线 shape 按上节口径验证。
2. 正文汉字数达标（本例 md 2945／docx 2965，区间 2500–3000）。
3. **直引号 0**（统计只看文本节点，勿统计 XML 属性引号）。
4. **文号不得自拟**：模型稿自拟"中发〔2026〕1 号"须删除；引用"江乡振组〔2026〕2 号"等必须在来文/工作要点中核实存在。
5. 引语先核出处再写：如"寻根·文脉·乡愁"经工作要点第 1280 行核实后方写入；"30 余篇"等口径改回工作记录原文，不拔高。
6. 非本专项的荣誉不计（本次删"全国社科工作中表现突出集体/个人"，非乡村振兴专项）。
7. 结尾依母本无"特此报告。"；落款日期留"2026年11月　日"待填；联系人沿用母本（王啸）待核。

## 五、本次交付结构（xc）

`out/self`（本模型稿）、`out/deepseek-v4.1-flash`、`out/kimi-k3.1-pro` 各一稿并计汉字数；`out/最终版/` 放终稿 md、比稿说明、报送稿 docx；`交付/乡村振兴总结_四稿与最终版.zip` 打包七件（四稿+最终版 md+docx+比稿说明）。比稿要点与"工作重点／主要举措／阶段性任务目标"显性标注做法见 `xc/out/最终版/比稿说明.md`。模型替代记录：glm5.3flash 在 opencode-go 路由不可用（glm-5.3-flash 亦不可用），第三路以 kimi-k3.1-pro 顶替。

## 六、关联

- 红线参数与 run XML 出处、母本行距裁定：[1cac4b9f](document:1cac4b9f-0c22-492c-b311-1a62573a1352)。
- 公文通用字体/间距规范与格式缺陷自检：[社科联公文岗位规则](document:e2e3baba-3517-5d6b-bb10-0581f5286143)、《公文docx格式生成与自检教训》（5cf15fd9-5bf1-5391-bec8-1bfdbb5cd098）。
- 一页式版式参数（模板3）：[专项经费划拨汇报要点](document:67f97f77-5ce1-40e2-8267-e77b9a80d23a)。
