<div align="center">

<h1><img src="./assets/tgfind.svg" width="36" height="36" align="absmiddle" alt=""> TGfind</h1>

**发现 Telegram 公开频道，分析订阅增长，追踪帖子传播。**

[**打开 TGfind**](https://tgfind.io/zh-hans) · [AI 搜索](https://tgfind.io/zh-hans/ai-search) · [搜索帖子](https://tgfind.io/zh-hans/posts) · [English](./README.md)

收录 **160 万+** 频道、群组、机器人和小程序 · 日均浏览量 **8 万+** · 日均请求量 **300 万+**

</div>

## 这个频道值得投放吗？

截图中的 Major Community 有 **921 万订阅者**，7 天内净减少了 **24.37 万人**。页面没有显示帖子发布后 24 小时的平均阅读量。要估算一条推广帖能有多少人看，可以从哪里入手？

| 订阅变化 | 提及与转发 |
| :---: | :---: |
| [![Major Community 的订阅人数、7 天净增长和 30 天趋势](./assets/channel-analytics.png)](./assets/channel-analytics.png) | [![提及该频道的社区与原帖链接](./assets/traffic-sources.png)](./assets/traffic-sources.png) |

1. **找同类频道。** 在 [AI 搜索](https://tgfind.io/zh-hans/ai-search) 输入「介绍 Telegram 游戏的英语频道」，也可以在[频道目录](https://tgfind.io/zh-hans/channels)按主题、地区或增长幅度筛选。
2. **对照阅读量。** 缺少均值时，可以从各个频道选取发布时间相近的帖子，比较阅读量和互动率。仅凭订阅人数下降无法认定刷量。
3. **回到原帖。** 沿着提及和转发记录查看原文。如果候选频道经常互相转载，投放前就要考虑受众可能重叠。

<details>
<summary><strong>更多截图</strong> · 首页、增长榜、AI 搜索和平台限制</summary>

[![TGfind 首页与搜索框](./assets/home-hero.png)](https://tgfind.io/zh-hans)
[![近 7 天增长榜](./assets/live-rankings.png)](https://tgfind.io/zh-hans/channels)
[![用自然语言查找频道](./assets/ai-search.png)](https://tgfind.io/zh-hans/ai-search)
[![近期平台限制记录](./assets/bans-monitor.png)](https://tgfind.io/zh-hans/restrictions)

</details>

## 探索 Telegram 公开数据

| 想做什么 | 从哪里开始 |
| --- | --- |
| 追踪话题或网址 | [搜索公开帖子](https://tgfind.io/zh-hans/posts)，限定时间范围，按阅读量、转发数或互动量排序。 |
| 整理候选名单 | 浏览[频道](https://tgfind.io/zh-hans/channels)、[群组](https://tgfind.io/zh-hans/groups)和[机器人](https://tgfind.io/zh-hans/bots)，保存到收藏夹或导出 CSV。 |
| 检查频道是否可用 | 查看[封禁与限制记录](https://tgfind.io/zh-hans/restrictions)，区分 iOS、Android 和全平台限制。 |
| 创建频道 | 用[免费创作者工具](https://tgfind.io/zh-hans/tools)检查用户名是否可用，制作头像和横幅。 |

无需登录即可浏览榜单。[新注册账号](https://tgfind.io/zh-hans/register)可免费试用 Pro 版 30 天。

## 技术架构

TGfind 仅索引 Telegram 公开数据，不读取私人聊天或私密群组。

- 多个采集节点分头获取新帖，系统保存订阅人数的历史快照，用于比较不同时段的增长情况。
- 全文搜索可定位关键词和链接，AI 搜索可根据受众描述匹配频道。AI 频道摘要支持 10 种语言。
- Cloudflare Workers 在边缘节点提供网页服务，R2 存储媒体资源。

## 反馈与联系

本仓库用于产品介绍和公开反馈。应用源码未公开。

[报告问题](https://github.com/songjian/TGfind/issues/new?template=bug-report.md) · [建议新功能](https://github.com/songjian/TGfind/issues/new?template=feature-request.md) · [提交收录](https://tgfind.io/zh-hans/submit)

由[宋健](https://songjian.org/)开发与维护 · [GitHub](https://github.com/songjian) · [X](https://x.com/songjian_dev) · [邮件](mailto:hi@songjian.org)

相关项目 · [Telefast](https://telefast.org/) 提供 Telegram 公开数据的分布式采集与同步服务。 [查看接入指南](https://github.com/songjian/telefast-api/blob/main/README.zh-CN.md)
