# 🚀 欢迎使用 Navelix 官方 Wiki 知识库

> **Navelix (Personal Digital Hub)** 是一款集成了 **AI 智能中枢、多用户协同工作空间、交互式甘特图、日历日程规划、全站链接健康巡检与商汤大模型监控** 的现代化个人/团队数字导航与效率大盘。

---

## 🌟 核心特性总览 (Key Features)

- **🤖 AI 智能工作流与项目拆解**：
  - 支持将复杂项目一键拆解为里程碑任务、工期偏移并自动匹配指派系统团队成员；
  - 自动注入全局实时书签、项目与日程上下文的 AI 智能对话助手。
- **👥 多用户协同与团队分工**：
  - 任务责任人指派、团队成员实时同步、多用户角色权限管理。
- **📊 交互式甘特图与四维项目大盘**：
  - 21 天甘特图时间轴、**🟢进度 / 🟢任务 / 🟡风险 / ⏱️最近更新** 四维健康度指标。
- **📅 日历日程与智能顺延**：
  - 本地时区精准对齐、逾期任务一键/定时自动顺延 (Rollover)、RFC 5545 iCalendar 标准外部日历订阅（Apple / Google / Outlook）。
- **🌐 跨设备云端全量同步**：
  - 35+ 项系统配置、个性化主题、壁纸、搜索引擎与账号凭据毫秒级持久化云漫游。
- **🔒 企业级安全与开放 API**：
  - SHA-256 个人 Access Token 鉴权、SSRF 防护、CSRF 校验、全量 SQLite 物理快照与 JSON 备份。

---

## 📚 快速文档导航 (Documentation Hub)

| 文档名称 | 描述说明 | 链接入口 |
| :--- | :--- | :---: |
| **🔌 REST API 开放接口规范** | 涵盖待办、日历、项目、AI 拆解、通知 Webhook 等全量 API 及 iOS 快捷指令、CI 流水线实战案例 | [[查看文档|REST-API-开放接口文档]] |
| **💻 GitHub 项目主页** | 查看项目源码、Release 发布版本、Docker 部署配置与贡献指南 | [前往仓库](https://github.com/timorpic/Navelix) |

---

## ⚡ 快速接入示例 (Quick Integration)

### 1. 发送消息通知到 Navelix
`ash
curl -X POST https://your-navelix-domain.com/api/notifications \
  -H  Authorization: Bearer nvx_live_YOUR_TOKEN \
  -H Content-Type: application/json \
  -d '{
    title: 🎉 欢迎使用 Navelix OpenAPI,
    content: 通过开放接口轻松集成自动化工作流！,
    source: api_test
  }'
`

### 2. Apple Calendar 外部日历订阅
在 iPhone / Mac 日历中添加日历订阅：
`	ext
webcal://your-navelix-domain.com/api/calendar/export?token=nvx_live_YOUR_TOKEN
`

---

*Navelix Core 遵循 MIT 开源协议 | 长期主义，让技术创造更多价值。*
