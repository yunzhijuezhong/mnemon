---
id: "5cf15fd9-5bf1-5391-bec8-1bfdbb5cd098"
title: "公文docx格式生成与自检教训"
description: "2026-11-05五中全会座谈会讲话比稿中暴露的docx格式缺陷——Heading样式主题蓝致蓝色字体、段距未显式归零致段间距异常；附成因定位与交付前格式自检清单"
status: "active"
created_at: "2026-11-11T23:47:04.000Z"
updated_at: "2026-11-11T23:47:04.000Z"
content_hash: "4c3c772e3afe0a74c83d29223b3a5f927ad228dd106edbdd8b0e37b281379e9b"
source_paths:
  - "/Users/wangxiao/Documents/lingxi-claw/20261112-07-32-55-554/dsh-mnemon-export-20261112/content/wiki/lesson-docx-geshi-zijian.md"
session_ids:
  []
memory_body_ids:
  []
---

## 事件与用户反馈（2026-11-05）
"在江门市社科理论界学习宣传贯彻党的二十届五中全会精神专家座谈会上的讲话"下发多个模型比稿，灵犀版综合胜出，但用户指出**格式遵循仍有问题：行距、段间距不符，且出现蓝色字体**，要求以后注意。

## 缺陷成因（已核实定位，非猜测）
用 docx-helper/office-transcoder 生成 docx 后按规则改 XML 时，只改了字体名、行距 line、缩进，**漏了颜色和段前后距的显式指定**，被样式级定义"反杀"：
1. **蓝色字体**：helper 自动生成的 Heading1/Heading2 样式带主题蓝 `<w:color w:val="2E74B5"/>`（另有 2B579A 等），run 级未设 `w:color` 时标题继承样式颜色→标题变蓝；`docDefaults` 还带 `<w:color w:val="333333"/>`（深灰），正文未显式设色也不呈纯黑。
2. **段间距异常**：段落 pPr 写了 `<w:spacing w:line="580" w:lineRule="exact"/>` 但**未写 before/after**，Heading 样式级 `before=360 after=200` 得以继承，标题段前后多出空隙。
3. **行距视觉不符**：行距本身已设 29 磅固定值（line=580 lineRule=exact），但与样式级段距、docGrid/snapToGrid 叠加后整体观感不符；往期真稿是"每段 spacing 仅 line=580 exact + docGrid linePitch=312 + snapToGrid"。

## 修复与自检清单（公文 docx 交付前逐项过）
1. **颜色**：每个 run 显式 `<w:color w:val="auto"/>`（或 000000）；同时把 styles.xml 里 Heading 等样式的主题色改为 auto，docDefaults 的 333333 改为 auto。凡"蓝色/灰色字"均为漏此项。
2. **段间距**：每个 pPr 的 spacing 必须写全 `w:before="0" w:after="0" w:line="580" w:lineRule="exact"`，不得省略 before/after（省略=继承样式，必出段距问题）。
3. **样式冲突**：保留 pStyle（标题大纲导航）时，必须同步清理 styles.xml 中该样式的 color/spacing，或确保段落级全部显式覆盖；不能只信段落级设置。
4. **对照真稿自检**：拿往期同类讲话的 document.xml 解包做字段级比对（rFonts、sz、color、spacing、ind、jc、sectPr），重点看 rPr 里是否缺色、spacing 是否缺 before/after。
5. 自检通过标准：全文无任何 `2E74B5/2B579A/333333` 等残留色值；所有 spacing 均含 before="0" after="0"；西文 Times New Roman、引号单独 run+hint=eastAsia、首行缩进 firstLineChars=200。

## 复用工具链
/workspace 内沉淀的 `patch_format.py` 修补脚本（run 拆分字体、引号拆 run、行距缩进）可复用，但须补上"颜色 auto + before/after 归零 + styles.xml 清洗"三步。
