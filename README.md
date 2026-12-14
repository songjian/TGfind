# TGfind

**Global discovery, search, and analytics for public Telegram channels, groups, and bots.**

English | [简体中文](./README.zh-CN.md)

🌐 Website: [tgfind.io](https://tgfind.io) · 𝕏 Updates: [@songjian_dev](https://x.com/songjian_dev) · 👤 Maintainer: [@songjian](https://github.com/songjian)

> This repository is the public overview and feedback hub for **TGfind**. It does not contain source code.

![TGfind Homepage — Discover & Analyze 1.6M+ Telegram Communities](./assets/home-hero.png)

---

## Quick Links

| Area | Link |
| :--- | :--- |
| **Directories & Rankings** | [Channels](https://tgfind.io/en/channels) · [Groups](https://tgfind.io/en/groups) · [Bots & Mini Apps](https://tgfind.io/en/bots) |
| **Search & Monitoring** | [AI Universal Search](https://tgfind.io/en/ai-search) · [Post Search](https://tgfind.io/en/posts) · [Bans & Restrictions](https://tgfind.io/en/restrictions) |
| **Free Creator Tools** | [Tools Hub](https://tgfind.io/en/tools) · [Username Checker](https://tgfind.io/en/tools/telegram-username-checker) · [AI Banner Maker](https://tgfind.io/en/tools/ai-banner-maker) · [Logo Maker](https://tgfind.io/en/tools/channel-logo-maker) · [Title & Bio Generator](https://tgfind.io/en/tools/channel-title-description-generator) |
| **Resources & AI Indexing** | [Blog](https://tgfind.io/en/blog) · [Submit a Channel](https://tgfind.io/en/submit) · [llms.txt](https://tgfind.io/llms.txt) |

---

## Why TGfind?

Telegram has become one of the most important real-time information networks in the world—spanning breaking news, regional reporting, cybersecurity, technology, finance, and niche communities. Yet researching or discovering public content on Telegram remains surprisingly difficult:

- Native search rarely surfaces communities unless you already know the exact `@username`.
- There is no native way to search across public posts by timeframe, reach, or forward velocity.
- It is hard to tell whether a channel's audience is organic or inflated with fake subscribers.
- When channels reference each other or suddenly get banned or restricted on iOS/Android, that context disappears quickly.
- Language barriers make cross-regional research slow and fragmented.

**TGfind is built to solve these everyday discovery and research problems—using public Telegram data only.**

---

## Problems TGfind Solves

### 1. Discovering Relevant Public Communities
Instead of guessing usernames in Telegram's native search, TGfind organizes **1.6M+ public channels, groups, bots, and Mini Apps** across **190+ countries and regions**.
- Filter by country, category, subscriber count, 7-day / 30-day growth, verification status, and quality rating.
- Use **AI Universal Search** to describe the audience, topic, or language you are looking for in plain natural language.

![TGfind Live Ecosystem Rankings](./assets/live-rankings.png)

![TGfind AI Universal Search](./assets/ai-search.png)

### 2. Finding Public Discussions as They Happen
When you need to see which public channels are talking about a specific event, topic, keyword, or link:
- **Post Search** lets you search across public channel and group posts.
- Narrow results by time window (24 hours, 7 days, 30 days) and sort by recency, views, forwards, or interactions.

### 3. Tracing Mentions, Forwards, and Community Connections
Public Telegram ecosystems grow through cross-mentions and forwards.
- **Traffic Sources & Mentions** shows which external public channels mention or forward a given channel across 24-hour, 7-day, 30-day, and all-time windows—with direct links back to the source posts.
- **Similar Communities** helps you pivot from one known channel to related ones in the same niche.

![TGfind Traffic Sources & Inbound Mentions](./assets/traffic-sources.png)

### 4. Distinguishing Real Engagement from Fake Subscribers
Subscriber counts alone can be misleading.
- Track historical **subscriber growth curves** (7d / 30d / 90d / all-time) alongside average post views and engagement rates (**ERR / ERR24**).
- **Subscriber Authenticity & Risk Assessment** evaluates abnormal engagement drops, sudden drawdowns, graph isolation, and artificial view patterns so researchers and partners can spot suspicious channels quickly.

![TGfind Channel Analytics, Authenticity Assessment & Growth Curves](./assets/channel-analytics.png)

### 5. Monitoring Channel Bans and Platform Restrictions
Public channels frequently face regional or platform-level enforcement.
- **Bans & Restrictions Monitor** tracks public channels, groups, and bots recently restricted on iOS, Android, or across all platforms, as well as banned or deleted entities, with detection timestamps and reasons.

![TGfind Bans & Restrictions Monitor](./assets/bans-monitor.png)

### 6. Researching Across Languages & Organizing Watchlists
Public Telegram spans dozens of languages and regions.
- Browse the platform and read **AI-generated channel summaries & diagnostics** in **10 languages**: English, Russian, Persian, Arabic, Simplified Chinese, Japanese, Korean, Vietnamese, Spanish, and Portuguese (with native RTL layout for Arabic and Persian).
- Save communities into **Collections** (private watchlists or shareable public lists) and export structured **CSV** files for offline analysis.

---

## Who Uses TGfind?

- **OSINT Researchers, Analysts & Journalists** — mapping public Telegram ecosystems, tracing inbound mentions, monitoring restrictions, and searching cross-language discussions.
- **Partnerships & Marketing Teams** — vetting channel authenticity, engagement health, and real reach before collaborating or sponsoring.
- **Community Operators & Creators** — discovering active niche channels, groups, and bots without wading through spam, plus accessing free creator utilities ([Username Checker](https://tgfind.io/en/tools/telegram-username-checker), [AI Banner Maker](https://tgfind.io/en/tools/ai-banner-maker), [Channel Logo Maker](https://tgfind.io/en/tools/channel-logo-maker), and [Title & Description Generator](https://tgfind.io/en/tools/channel-title-description-generator)).

---

## Scale & Engineering Overview

- **Live Scale:** **1.6M+** indexed public communities across **190+** countries and regions, serving **80K+ daily pageviews** and **3M+ daily requests** globally.
- **Edge-First Delivery:** Cloud-edge architecture powered by Cloudflare Workers and R2 for low-latency global browsing across 10 languages and native RTL layouts.
- **Search & Intelligence Pipeline:** Hybrid full-text and natural-language AI search, automated 10-language AI summaries, cross-channel mention attribution, and `ERR / ERR24` authenticity & risk scoring.
- **Maintainer:** Architected and maintained by [@songjian](https://github.com/songjian).

---

## Scope & Transparency

- **Public data only**: TGfind focuses strictly on publicly accessible Telegram channels, groups, bots, and public posts. It does not access private chats or private groups.
- **Easy to try**: Browse rankings and directories directly at [tgfind.io](https://tgfind.io). New accounts also receive a **free 30-day Pro trial** to test deeper analytics, post search, traffic sources, and restriction tracking.

---

## Feedback & Feature Requests

Have a research workflow that TGfind could make easier? Found a missing public channel or an issue?

- **Submit a missing public channel/group/bot**: [tgfind.io/en/submit](https://tgfind.io/en/submit)
- **Feature requests & bug reports**: Open an issue right here in this repository
- **Follow updates / DM**: [@songjian_dev](https://x.com/songjian_dev) on X
