---
id: "228aa309-ea1e-44bc-b859-e86937d4ca2a"
title: "kdocs-cli（金山文档 Skill）替代 dsh-wps 插件实测结论"
description: "2026-11-17 实测：金山文档官方 Skill（kdocs-cli）可完全替代 dsh-wps 插件，砍掉每轮约 10 万 token 的工具定义常驻开销；含安装、认证、测试矩阵与待决事项"
status: "active"
created_at: "2026-11-17T02:59:08.225Z"
updated_at: "2026-11-17T02:59:08.225Z"
content_hash: "82cf8f6a538dc0dd29d2fe130fc0b5073bb68be6e40e68c35e4a8b8fa482f7da"
source_paths:
  - "kdocs-skill/SKILL.md"
  - "kdocs-skill/scripts/setup.sh"
session_ids:
  - "mnemon-run-v1-a511395e-f793-4512-8799-07215e891da3"
memory_body_ids:
  []
---

# kdocs-cli（金山文档 Skill）替代 dsh-wps 插件实测结论

2026-11-17，应用户要求实测「金山文档 Skill 能否代替 dsh-wps 插件」。**结论：可以完全替代，且省下的正是工具定义常驻开销（每轮约 10 万 token）。**

## 安装与认证（已就位）

- kdocs-cli v2.4.0（linux/arm64 二进制，无需 Node）→ `/home/lcy/.local/bin/kdocs-cli`；该目录默认不在 PATH，需 `export PATH="/home/lcy/.local/bin:$PATH"`。自升级：`kdocs-cli upgrade`。
- Skill 已装入 `~/.dsh/skills/kdocs/`（含 SKILL.md、references/、scripts/setup.sh）。CLI 由 Skill 的 `scripts/setup.sh` 从 CDN（wpsai.wpscdn.cn/skillhub/pro）下载并 SHA256 校验。
- Token 认证：用户提供 Token 时用 `echo "<token>" | kdocs-cli auth set-token -`（stdin 模式避免 shell 转义），存入系统密钥链并自动验证；禁止在对话/日志/文件中回显 Token 明文。状态查询：`kdocs-cli auth status`。
- ⚠️ 本次用户在对话中明文发过 Token，已建议用户自行更换；本档案不保存其值。

## 实测矩阵（全部通过）

| 测试项 | 命令 | 结果 |
|---|---|---|
| Token 认证 | `auth set-token`（stdin） | ✅ 入系统密钥链，验证有效 |
| 搜文档 | `drive search-files '{"keyword":"意识形态"}'` | ✅ 约 1 秒，命中 MyWork/2026.11/1113意识形态科室报告 下的意识形态总结 docx |
| 读文档 | `drive read-file-content` | ✅ 整篇转 Markdown，质量与 mcp 读取一致 |
| 列目录 | `drive list-files` | ✅ 根目录 11 项正常 |
| 任意接口 | `kdocs-cli call <tool_name>` | ✅ 原始透传任意 SkillHub 接口 |
| 写路径 | `call create_file_with_content` | ✅ 新建 md 返回 file_id＋链接；空白文档不要带 body，改用 `create_file_with_content`（错误码 400001 提示） |
| 写后回读 | 独立读回 | ✅ 内容一致 |
| 表格选区 | sheet 读云上《立项一览表.xlsx》 | ✅ 单元格结构正常 |

同题对比：同一搜索操作两套工具返回同源数据结构（都打到 SkillHub 后端 mcp-center.wps.cn），速度相当（约 1 秒）。

## 两套方案关键差别

| | dsh-wps 插件 | 金山文档 Skill |
|---|---|---|
| 工具常驻开销 | ~338 个 `mcp__wps__*` 工具定义每轮重发（估计 10 万+ token） | 0——Skill 仅在云文档任务时装载（SKILL.md 约 1 万 token，用完即弃） |
| 调用方式 | 直接函数调用 | bash 调 `kdocs-cli <service> <action> [json]`（约 154 个子命令＋`call` 透传） |
| 认证 | 浏览器 OAuth，token 存 `~/.dsh/dsh-wps.json` | Token 直接入系统密钥链 |
| 升级 | 重装插件 | `kdocs-cli upgrade` 自升级 |

服务覆盖：drive(33) / sheet(29) / otl(7) / dbsheet(53) / wpp(9) / aippt(10) / wps(6) / pdf(5) / kwiki(10) + raw call，与 dsh-wps 全家桶等价。

## 背景：为什么换

2026-11-17 会话核算：单轮请求约 206K token 中，对话历史（含 20 个压缩块）仅约 50K，而系统提示＋工具定义约 150K+，其中 dsh-wps 的 338 个工具定义占约 10 万——换成 kdocs Skill 即砍掉这部分固定开销。

## 待用户决定（截至本档案时未决）

1. 是否禁用 dsh-wps 插件（影响该配置下所有会话，禁用后每轮立省约 10 万 token）。
2. 测试建的 `kdocs-cli测试-可删除.md`（云盘根目录，file_id: xVU3LBis5rMZFFxoKPnQrxg4K7ja27i25）是否删除——删除不可逆，等用户确认。

## 相关

- 人才总结系列档案：document:af9a6b7b-1588-495a-8d36-713feb5b7eb4、document:1cac4b9f-0c22-492c-b311-1a62573a1352、document:d89d767e-49c0-4d62-a49d-9a513345b5ed（云文档读写可改走 kdocs-cli）
