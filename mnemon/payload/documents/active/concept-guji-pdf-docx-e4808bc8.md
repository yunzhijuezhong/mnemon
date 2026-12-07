---
id: "e4808bc8-5c55-5f28-a3ad-f1332830c3de"
title: "古籍PDF与DOCX制作流程"
description: "从识典古籍网站提取古籍文本，翻译为现代汉语，生成带书签/导航的PDF和DOCX文件的完整技术流程"
status: "active"
created_at: "2026-11-11T23:47:04.000Z"
updated_at: "2026-11-11T23:47:04.000Z"
content_hash: "13cd8713d3402c92a6aa526357c387ce95fd191b8f43b4a7b097c0190878ce6e"
source_paths:
  - "/Users/wangxiao/Documents/lingxi-claw/20261112-07-32-55-554/dsh-mnemon-export-20261112/content/wiki/concept-guji-pdf-docx.md"
session_ids:
  []
memory_body_ids:
  []
---

## 总体流程

1. **数据提取**：识典古籍网站 → 爬取章节目录 + 段落数据 → 缓存JSON
2. **翻译处理**：OpenCC繁简转换 → AI逐批语义翻译（文言文→现代白话文）
3. **文档生成**：reportlab生成PDF + python-docx生成DOCX

## 已完成的古籍

| 书名 | 网站ID | 段落 | 产物 |
|------|--------|------|------|
| 医闾集 | SK3002 | 2767 | 医闾集_v3.pdf / 医闾集.docx |
| 東所先生文集 | CADAL02061481 | 2419 | 东所先生文集.pdf / 东所先生文集.docx |

## 技术要点

### 1. 识典古籍数据结构

- 页面数据：`window._ROUTER_DATA` → `loaderData` → `bookInfo.catalog.chapters`
- 章节目录：递归 `subChapters`，叶子节点有 `paragraphList`
- 段落内容：`content`（JSON，含 `lines[].logicSentenceId`）和 `translateContent`（译文JSON，含 `sentences[].logicSentenceId`）
- 繁简：原文为繁体，需用 `OpenCC('t2s')` 转简体
- 对齐：原文 `lines[].logicSentenceId` 与译文 `sentences[].logicSentenceId` 匹配
- 非叶子节点有译文的段落必须跳过（与子节点内容重复）
- 叶子节点首段标题去重（过滤 ●、空格、句号后比对）

### 2. 翻译策略

- **有译文的古籍**：直接使用网站提供的 `translateContent`，按 `logicSentenceId` 对齐
- **无译文的古籍**：
  - 第一步：OpenCC繁简转换填入 `translateContent`（自动化）
  - 第二步：AI逐批语义翻译（按章节组织，每轮处理一个章节）
  - 机器翻译（Google/Bing/有道等）对古典文言文质量不可接受（人名地名严重失真）
- 翻译规范：人名地名官职名保持原样、文言虚词替换为现代对应词、省略主语/宾语根据上下文补全

### 3. PDF生成（reportlab）

- 字体注册：`.ttc`文件需 `subfontIndex=0`，传字体名而非文件路径给 `ParagraphStyle`
- 书签：`canv.bookmarkPage` + `canv.addOutlineEntry`，层级不可跳级需占位 `OutlineEntry`
- 排版：宋体14pt原文、楷体14pt译文、黑体18/15/13pt标题、行距21pt、首行缩进2字符、段间距0
- 每篇内原文集中+译文集中排版（不逐段交替）

### 4. DOCX生成（python-docx）

- 标题用 `Heading 1/2/3` 样式 → Word导航窗格自动显示
- 中文字体用 `eastAsia` XML属性（`qn('w:eastAsia')`）
- 排版参数与PDF一致

### 5. 常见问题

- 字体注册后 `ParagraphStyle` 报 `ValueError`：`registered_fonts` 的值要用注册名（如 `'SimSun'`），不能用文件路径
- 书签层级跳级 `ValueError("can't jump from -1 to level 1")`：插入占位 `OutlineEntry` 填充中间层级
- 译文段间距比行距宽：`spaceAfter` 设为0
- 古典文言文机器翻译不可用：Google Translate zh-TW→en→zh-CN 两步法人名地名严重失真，必须用AI语义翻译

## 提示词模板

通用古籍转换提示词（识典古籍 → PDF/DOCX）已于 2026-11-05 由用户重新提供并沉淀，源文件凭证见 raw/提示词集合#古籍PDF制作提示词。

提示词补充口径（2026-11-05）：
- 多版本选择：优先目录层级完整、卷次无重复、叶子章节较多的版本作主版本；其他版本仅作译文补充，不采用其目录结构。
- 约 5% 段落无译文，多为结构性标题（"言行录""提要""存稿"等）与编者姓名，不补译；实质内容缺失从其他版本补时，不同版本有繁简/异体差异，**不能用原文前 N 字直接匹配**，须按 logicSentenceId 或语义比对。
- 排版：A4 页边距上下左右各 25mm；西文与阿拉伯数字统一 Times New Roman；不加"[译]"标记，完全依靠字体区分。

## 工作目录

所有中间文件和产物存放在工作区：`D:\Backup\tmp\20260920-20-09-33-135\`

- `新书_東所先生文集/`：東所先生文集全部章节段落缓存
- `cache_data/`：医闾集两版本全部章节段落缓存
- `build_pdf_v3.py`：医闾集PDF生成脚本
- `build_docx.py`：医闾集DOCX生成脚本
- `build_dongsuo_pdf.py`：東所先生文集PDF生成脚本
- `build_dongsuo_docx.py`：東所先生文集DOCX生成脚本
