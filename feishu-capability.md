---
layout: default
title: 飞书能力核验
---

# 飞书能力核验

- 核验日期：2026-07-19
- 方式：官方文档与账号表面只读检查
- 结论：`PARTIAL`，不是端到端通过

## 已确认

| 能力 | 证据 | 可以说明 |
|---|---|---|
| 工作台网页应用 | [飞书官方教程](https://open.feishu.cn/document/embed-web-app-into-feishu-workbench/introduction) | H5/web 应用可以嵌入飞书工作台，并配置桌面与移动入口 |
| OAuth 授权登录 | [获取授权码](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/authen-v1/authorize/get) | 浏览器授权、回调 `code/state`、凭证和用户信息路径存在；授权码五分钟且单次使用 |
| Aily 技能 API | [调用技能](https://open.feishu.cn/document/aily-v1/app-skill/start) | 自建应用可使用 JSON 式输入输出同步调用技能；文档限额为 100 次/分钟，并要求运行技能权限 |
| 账号表面 | 团队账号只读检查 | 可进入企业自建应用创建界面和 Aily 界面，但不等于应用级权限已通过 |

## 尚未运行

- 本项目专用企业自建应用的创建、发布、安装和管理员审核。
- HTTPS OAuth 回调、`state` 校验、服务端换取身份与最小权限配置。
- 已映射、未知、停用和跨顾问四类角色拒绝测试。
- 本项目专用 Aily 应用/技能、运行技能权限和真实结构化调用。
- 超时、429/5xx、重试、输出模式、中文质量和数据处理边界测试。
- 从工作台进入到生成、四检、人工批准和手工导出的端到端旅程。

## 允许的当前主张

> 飞书工作台网页应用、OAuth 授权登录与 Aily 技能 OpenAPI 均存在明确官方接入路径；方案将飞书作为优先入口，Aily 技能仅在权限与真实调用核验后作为优先模型适配候选。

## 当前不能使用的主张

> 真实飞书登录、Aily 生成、通知和审核链路已经跑通。

真实测试只可使用代理数据，并需创建独立测试应用与技能，不能改动无关既有应用。
