# ~/.agents/ — AI Skills 管理仓库

统一管理所有 AI Agent 的自定义技能（Skills），通过 [skills-sync](https://www.npmjs.com/package/@garyhobson/skills-sync) 备份和同步到 GitHub。

---

## 快速恢复

> *由 [skills-sync](https://www.npmjs.com/package/@garyhobson/skills-sync) 自动维护，请勿手动编辑此章节*

```bash
npm install -g @garyhobson/skills-sync
skills-sync init git@github.com:Qson8/skills-sync.git
```

---

## 目录结构

> *由 [skills-sync](https://www.npmjs.com/package/@garyhobson/skills-sync) 自动维护，请勿手动编辑此章节*

```
~/.agents/
  README.md
  skills/                 <- 全局 Skills 主目录
```

---

## Groups

> *由 [skills-sync](https://www.npmjs.com/package/@garyhobson/skills-sync) 自动维护，请勿手动编辑此章节*

暂无 group。使用 `skills-sync group add <name> <skill...>` 创建。

---

## 全局 Skills

> *由 [skills-sync](https://www.npmjs.com/package/@garyhobson/skills-sync) 自动维护，请勿手动编辑此章节*

存放于 `~/.agents/skills/`，共 7 个。

| Skill | 说明 | 更新时间 |
|-------|------|----------|
| `daily-news-report` | 基于预设 URL 列表抓取内容，筛选高质量技术信息并生成每日 Markdown 报告。 | 2026-04-03 |
| `gstack` | Fast headless browser for QA testing and site dogfooding. Navigate pages, interact with elements, verify state, diff before/after, take annotated screenshots, test responsive layouts, forms, uploads, dialogs, and capture bug evidence. Use when asked to open or test a site, verify a deployment, dogfood a user flow, or file a bug with screenshots. (gstack) | 2026-04-03 |
| `last30days` | "Deep research engine covering the last 30 days across 10+ sources - Reddit, X/Twitter, YouTube, TikTok, Instagram, Hacker News, Polymarket, and the web. AI synthesizes findings into grounded, cited reports." | 2026-04-03 |
| `mvp-idea-generator` | 从Reddit挖掘真实用户痛点，生成7天可构建的MVP方案。当用户需要产品创意验证、市场痛点分析、MVP设计、创业方向评估、寻找PMF或验证SaaS想法时，必须使用此技能。 | 2026-04-03 |
| `refactor-flutter` | Refactor Flutter/Dart code to improve maintainability, readability, and performance. This skill applies Dart 3 features like records, patterns, and sealed classes, implements proper state management with Riverpod or BLoC, and uses Freezed for immutable models. It addresses monolithic widgets, missing const constructors, improper BuildContext usage, and deep nesting. Apply when you notice widgets doing too much, performance issues from unnecessary rebuilds, or legacy Dart 2 patterns. | 2026-04-03 |
| `swiftui-expert-skill` | Write, review, or improve SwiftUI code following best practices for state management, view composition, performance, macOS-specific APIs, and iOS 26+ Liquid Glass adoption. Use when building new SwiftUI features, refactoring existing views, reviewing code quality, or adopting modern SwiftUI patterns. | 2026-04-03 |
| `web-access` | 所有联网操作必须通过此 skill 处理，包括：搜索、网页抓取、登录后操作、网络交互等。 | 2026-04-03 |
