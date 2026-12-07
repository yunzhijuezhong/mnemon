---
id: "5526d2ac-9113-4dc8-93f7-5ac10496a8de"
title: "业务综合管理系统后台勘察：三痛点实测证据与安全发现"
description: "admin后台只读勘察结论：批量/备份/审批重载三痛点证据、端点清单与安全发现，供改造需求清单引用"
status: "active"
created_at: "2026-11-19T06:13:23.597Z"
updated_at: "2026-11-19T06:13:23.597Z"
content_hash: "c82875e925c76fc8f4310c6a0c73416f0ed16650aa0526eb548fe27fb57e0162"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-19d7653a-98d2-49d2-b4b0-03aa94d80682"
memory_body_ids:
  []
---

# 业务综合管理系统后台勘察（2026-11-19 只读实测）

为"改造需求清单"提供实测证据的后台页面只读勘察结论。业务背景见 [2026年社科联重点工作台账](project-2026-zongdian-taizhang)（文档 id `890fc79c-3eab-5a56-8bf9-3107a69be86c`，其中载明业务综合管理系统运维项目 2026-2027）。

## 痛点① 批量操作是伪批量
- 批量按钮存在（`onLixiangBatchSuccess` 等），但只收集勾选 id 后打开模态框 `myModal13`（批量审核通过，含市社科联意见 textarea，默认"同意立项"）；`myModal14` 为批量不通过。
- `batch_success_ok()` 实现：对每个 `input[name='lixiangItem']:checked` 各发一次 `axios.post('/admin/yw/changeLiXiangResult', {id, status:'立项通过', opinion})`，再用 `setInterval` 轮询 `successNum===sum` 后 `alert_msg` + `location.reload()`。**单条请求失败即永久空转**（轮询条件永不满足）。
- 专家分配仅单项目×多专家：`/admin/yw/assign`、`/admin/yw/assign2`（`{pid, experts[]}`），无跨项目批量分配。
- 导出：`exportExcelOK1()` 用隐藏表单 POST `/admin/yw/exportExcel`，`param={status:'待立项分配', names:[选中专家名]}`，无行级勾选导出。

## 痛点② 完全没有备份/回滚
- 12 个后台页面"备份/回滚/恢复/backup"命中数全部为 **0**，删除即物理消失：`/notice/delete2`、`/notice/delete`、`/admin/yw/deletePing2` 等均为硬删除。

## 痛点③ 审批动作→整页重载
- 24 处 `axios.post → location.reload()` 配对，覆盖 `/admin/yw/changeLiXiangResult`、`/expert/ywJieXiangAudit` 等 11 个审批端点；`ywCurrentProject.html` 单页 32 处 `location.reload()`。
- 同模式页面：pinglun（`/admin/yw/deletePing2`）、zwList（`/login/checkLogin3`、`/admin/zw/assign`）、noticeList（`/notice/delete2`）。

## 分页与数据形状
- 分页：`POST /admin/yw/projectByPage {pageSize, currentPage, status}`，页面初始化 `projectByPage1..4(20,1,status1..4)`，Vue `v-for` 渲染 `data1..4` / `companyNumbers1..4`。
- 列表数据含项目字段 + 申报人字段（id/userId/projectName/discipline/name/company/gender/birthday/title/post/education/degree/specialty/tutor/phone/email/address）。

## 安全/技术面发现
- **PII 仅 base64 混淆**：phone/email/address 等以 base64 形式直接进 JSON（如 phone=`MTM0MjQwNTAwMzI=`）。
- **口令**：策略严格（12-18 位、大小写字母+数字+`!+-/.@#$%^&*` 特殊字符至少两类）但以 `hex_md5` **无盐**传输/存储（`/userInfo/changePassword`，配 `md5.js`）。
- **输入校验**：用 SQL 关键字黑名单正则（`and|exec|insert|select|drop|grant|...|or|\*|\+|;|>|<|%`）当防注入（`batch_success_ok` 内 `reg2`）。
- **UEditor 上传面**：`ueditor.config.js?v=1.1`，`serverUrl: "/ueditor/go"`，工具栏含 simpleupload/attachment/insertvideo/scrawl 等上传入口。
- **CSRF**：axios 请求未见 CSRF token。
- 会话/角色端点：`/login/checkLogin`、`/login/checkLogin2`、`/login/checkLogin3`、`/login/getRole`、`/login/getUsername`、`/login/exit`、`/email/countMyUnreadEmail`。

## 勘察页面清单
`ywCurrentProject.html`（32 处 reload）、`userChangePassword.html`、`emailhistory.html`、`pinglun.html`、`zwList.html`、`ywBlackList.html`、`noticeList.html`、`addNotice.html` 等 12 个后台页面（均含 UEditor 引入）。

## 用途
改造需求清单终稿（由终稿撰写子代理产出 `改造需求清单_终稿.md`）的证据基础；后续改造方案（真批量接口、软删除/备份、局部刷新替代整页 reload、安全加固）应引用本记录的端点与实现细节。
