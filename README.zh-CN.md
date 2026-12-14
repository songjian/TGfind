# TGfind

**面向全球公开 Telegram 频道、群组与机器人的发现、搜索与数据分析平台。**

[English](./README.md) | 简体中文

🌐 官网：[tgfind.io](https://tgfind.io) · 𝕏 动态：[@songjian_dev](https://x.com/songjian_dev) · 👤 维护者：[@songjian](https://github.com/songjian)

> 本仓库仅用于 **TGfind** 的产品介绍与公开反馈收集，不包含任何源码。

![TGfind 首页 — 发现与分析 160 万+ Telegram 公开社区](./assets/home-hero.png)

---

## 快捷入口

| 模块 | 直达链接 |
| :--- | :--- |
| **目录与排行榜** | [频道榜](https://tgfind.io/zh-hans/channels) · [群组榜](https://tgfind.io/zh-hans/groups) · [机器人与 Mini Apps](https://tgfind.io/zh-hans/bots) |
| **搜索与监控** | [AI 智能搜索](https://tgfind.io/zh-hans/ai-search) · [公开帖子搜索](https://tgfind.io/zh-hans/posts) · [封禁与限制监控](https://tgfind.io/zh-hans/restrictions) |
| **免费创作者工具** | [工具合集](https://tgfind.io/zh-hans/tools) · [用户名可用性检查](https://tgfind.io/zh-hans/tools/telegram-username-checker) · [AI 横幅制作](https://tgfind.io/zh-hans/tools/ai-banner-maker) · [频道 Logo 制作](https://tgfind.io/zh-hans/tools/channel-logo-maker) · [标题与简介生成](https://tgfind.io/zh-hans/tools/channel-title-description-generator) |
| **资源与 AI 索引** | [博客](https://tgfind.io/zh-hans/blog) · [提交收录](https://tgfind.io/zh-hans/submit) · [llms.txt](https://tgfind.io/llms.txt) |

---

## 为什么做 TGfind？

Telegram 已成为全球最重要的实时信息网络之一，覆盖突发新闻、区域动态、网络安全、科技、金融以及各类垂直社区。但想在 Telegram 上高效地查找和验证公开信息，实际体验却非常糟糕：

- **找不到目标社区**：除非你已经知道准确的 `@username`，否则 Telegram 自带搜索很难帮你发现优质公开频道和群组。
- **搜不到公开讨论**：原生客户端无法按时间范围、阅读量或转发热度跨频道检索公开内容。
- **分不清真假活跃**：只看订阅人数很容易被刷粉、僵尸号或异常涨粉误导。
- **看不清传播与封禁动态**：频道之间如何互相提及、引流，或者某频道何时在 iOS / Android 上被限制或封禁，缺乏系统追踪。
- **跨语种调研门槛高**：面对俄语、波斯语、阿拉伯语、日韩语等不同地区的公开频道，理解与整理成本很高。

**TGfind 正是为了解决这些日常发现与调研痛点而生，且仅面向 Telegram 公开数据。**

---

## TGfind 解决的核心问题

### 1. 告别盲搜，高效发现全球公开社区
收录覆盖 **190+ 国家与地区** 的 **160 万+** 公开 Telegram 频道、群组、机器人及 Mini Apps：
- 支持按国家/地区、垂直分类、订阅规模、7 天 / 30 天增长趋势、官方认证与综合评级筛选。
- 提供 **AI 智能搜索**，直接用自然语言描述你想要的目标受众、主题或语种即可匹配相关社区。

![TGfind 实时生态排行榜](./assets/live-rankings.png)

![TGfind AI 智能搜索](./assets/ai-search.png)

### 2. 实时检索公开讨论与热点动态
当你需要了解某个事件、关键词或链接正在哪些公开社区被讨论时：
- **公开帖子全文搜索**支持跨公开频道与群组检索内容。
- 可按 24 小时、7 天、30 天筛选时间窗口，并按最新发布、阅读量、转发数或互动量排序。

### 3. 追踪频道间的提及、转发与关联网络
公开 Telegram 生态高度依赖频道间的互相转发与引用：
- **流量来源与提及追踪**展示外部公开频道对目标频道的提及与转发情况（支持 24 小时 / 7 天 / 30 天 / 全部时间），并可直接溯源至原始帖子。
- **相似社区推荐**帮助你从一个已知频道快速拓展发现同领域关联社区。

![TGfind 流量来源与入站提及溯源](./assets/traffic-sources.png)

### 4. 识别假粉、异常刷量与高风险频道
避免仅凭粉丝数误判频道质量：
- 查看 7 天 / 30 天 / 90 天及历史全周期 **订阅增长曲线**、平均阅读量与互动率（**ERR / ERR24**）。
- **订阅真实性与风险评估**综合异常低互动、大幅回撤、关系图谱孤立度、异常阅读分布等信号，帮助研究者和合作方快速识别可疑与假粉频道。

![TGfind 频道数据分析、真假粉评估与订阅增长曲线](./assets/channel-analytics.png)

### 5. 监控频道封禁与平台限制变化
公开频道经常面临区域限制或平台封禁：
- **封禁与限制动态监控**追踪近期在 iOS、Android 或全平台被限制，以及被封禁/删除的公开频道、群组与机器人，记录发现时间与原因。

![TGfind 频道封禁与平台限制实时监控](./assets/bans-monitor.png)

### 6. 打破语言障碍，高效管理研究清单
- 支持 **10 种语言**界面与 **AI 多语种摘要与深度诊断**（英语、简体中文、俄语、波斯语、阿拉伯语、日语、韩语、越南语、西班牙语、葡萄牙语，阿拉伯语与波斯语原生支持 RTL 镜像布局）。
- 支持将目标社区整理到 **自定义收藏夹（Collections）**（可私密管理或公开分享），并支持导出结构化 **CSV** 便于离线分析。

---

## 适用人群

- **OSINT 研究员、情报分析师与记者**：梳理公开 Telegram 生态、追踪入站提及与传播源、监控封禁动态、开展跨语种公开情报调研。
- **品牌合作与增长团队**：在合作或投放前核验频道真实活跃度、受众画像与风险信号。
- **社区运营者与创作者**：摆脱垃圾信息干扰，高效发现高质量频道、群组与机器人，并免费使用全套创作者工具（[用户名可用性检查](https://tgfind.io/zh-hans/tools/telegram-username-checker)、[AI 横幅制作](https://tgfind.io/zh-hans/tools/ai-banner-maker)、[频道 Logo 制作](https://tgfind.io/zh-hans/tools/channel-logo-maker)、[标题与简介生成](https://tgfind.io/zh-hans/tools/channel-title-description-generator)）。

---

## 线上规模与工程概览

- **线上规模**：持续索引覆盖 **190+** 国家/地区的 **160 万+** 公开社区，日均承载 **8 万+ 真实 PV** 与 **300 万+ 请求**。
- **云边协同交付**：基于 Cloudflare Workers 与 R2 构建全球边缘分发架构，原生支持 10 语种与 RTL 低延迟访问。
- **搜索与数据智能**：融合全文检索与自然语言 AI 语义发现、10 语种自动化 AI 摘要、跨频道提及流量图谱与 `ERR / ERR24` 真假粉风险建模。
- **架构与维护**：由 [@songjian](https://github.com/songjian) 主导架构与持续维护。

---

## 数据边界与试用说明

- **仅限公开数据**：TGfind 严格聚焦于公开可访问的 Telegram 频道、群组、机器人与公开帖子，不涉及任何私人聊天或私密群组。
- **轻松体验**：访问 [tgfind.io](https://tgfind.io) 即可直接浏览目录与榜单；新注册账号默认获赠 **30 天免费 Pro 试用**，可体验深度分析、公开帖子搜索、流量来源与封禁追踪等功能。

---

## 反馈与建议

如果你有希望支持的研究场景、发现漏收录的公开频道，或有任何产品建议：

- **提交漏收录的公开频道/群组/机器人**：[tgfind.io/zh-hans/submit](https://tgfind.io/zh-hans/submit)
- **功能建议与问题反馈**：直接在本仓库提交 Issue
- **关注动态 / 私信交流**：X（Twitter）[@songjian_dev](https://x.com/songjian_dev)
