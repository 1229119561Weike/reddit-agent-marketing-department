# Reddit Agent Marketing Department

> 🌐 **[English](#english)** · **[中文](#中文)**

---

<a id="english"></a>

## English

A clean, English-only, marketplace-ready **Matrix department template** for automated Reddit growth, community marketing, and lead scouting — powered by AI agents.

> Built for [Matrix](https://matrix.build) — the AI Company OS. Import this department to instantly add Reddit marketing capabilities to your agent company.

## What this gives you

- 🔍 **Subreddit research** — Discover and evaluate communities where your target users hang out
- 🎯 **Community-fit analysis** — Score subreddits by relevance, rules, and promotion risk
- 🧭 **Lead scouting** — Find prospects asking questions your product can answer
- ✍️ **Reddit-native drafting** — Generate posts, comments, and DMs that sound human, not AI
- 🛡️ **Anti-AI-slop review** — Strip telltale AI phrasing before anything goes public
- 📅 **Launch seeding plans** — Staggered posting schedules with cooldown management
- ✅ **Approval-gated publishing** — Every public action requires your explicit approval
- 📊 **Outcome logging** — Track published posts, engagement, and proof

## Why it exists

Most Reddit marketing fails because it either sounds like spam or sounds like AI. This department solves both problems by combining real community research, natural copywriting, and anti-AI-slop review into a single workflow — with human approval gates on every public action.

It's not a posting bot. It's an AI marketing department that researches, drafts, reviews, and stages — then waits for you to approve before anything goes live.

## Department structure

```
reddit-agent-marketing-department/
├── README.md                              # This file
├── RULES.md                               # Department operating rules (English-only)
├── skills/
│   ├── reddit/                            # Public Reddit JSON API research tool
│   │   ├── SKILL.md
│   │   └── scripts/
│   │       ├── reddit_api.py
│   │       ├── search_posts.py
│   │       ├── get_posts.py
│   │       ├── get_subreddit.py
│   │       ├── get_post.py
│   │       ├── get_user.py
│   │       └── credential.py
│   ├── reddit-growth-operator/            # Full growth planning + anti-AI-slop workflow
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── reddit-account-karma-and-risk.md
│   │       ├── reddit-content-sop.md
│   │       ├── reddit-ai-tool-promotion.md
│   │       ├── reddit-anti-ai-slop-writing.md
│   │       ├── reddit-community-map.md
│   │       └── reddit-github-and-viral-ideas.md
│   └── reddit-marketing-service-guide/    # User-facing intake & routing
│       └── SKILL.md
├── memory/
│   └── knowledge/
│       ├── index.md
│       ├── reddit-template-operating-boundary.md
│       ├── reddit-publishing-safety-gates.md
│       └── reddit-cooldown-and-retry-deduplication.md
└── artifacts/
    └── marketplace-template-handoff.md
```

## How to use

### Option A: Import into Matrix

1. Open [Matrix](https://matrix.app)
2. Create a new department or import this template
3. Copy the `skills/`, `memory/`, and `RULES.md` into your department root
4. The department is ready to receive Reddit marketing work

### Option B: Standalone reference

Use the skills and memory as reference material for your own Reddit growth system. The workflows are platform-agnostic but optimized for Matrix's agent company model.

## Skills included

### `reddit` — Public Reddit Research

No API key required. Uses Reddit's public JSON API to fetch posts, comments, subreddit info, and user profiles. Supports sorting (hot, new, top, rising, controversial), time filters, and search across subreddits.

### `reddit-growth-operator` — Growth Planning & Copy Review

The core skill. Covers:
- Account trust, karma, and risk management
- Post/comment SOPs for knowledge-base, hot-topic, resource, and story formats
- AI-tool promotion patterns and soft-ad examples
- Anti-AI-slop writing rules with banned vocabulary and structure checks
- Community maps for startup, product, design, marketing, and AI subreddits
- GitHub/Reddit viral mechanics and technical workflow ideas

### `reddit-marketing-service-guide` — User Intake

A choice-based intake system that routes users to the right service path:
- **A.** Find relevant subreddits and communities
- **B.** Draft a natural Reddit post or comment
- **C.** Build a full Reddit launch/seeding plan
- **D.** Review draft for spam risk and AI-sounding copy
- **E.** Show handoff guide

## Safety posture

- All external Reddit actions require explicit user approval
- No account buying, vote manipulation, karma farming, or ban evasion
- No impersonation or undisclosed affiliation
- Cooldown management prevents over-posting
- Anti-AI-slop review on every piece of public-facing copy

## Memory included

Three reusable belief cards that keep the department operating safely:

1. **reddit-template-operating-boundary.md** — What to keep vs. exclude in a template department
2. **reddit-publishing-safety-gates.md** — Approval gates and risk signals before any external action
3. **reddit-cooldown-and-retry-deduplication.md** — Cadence management, duplicate prevention, and approval backlog handling

## Requirements

- [Matrix](https://matrix.build) account (for full agent company integration)
- Reddit integration connected in Matrix (for publishing actions)
- No API key needed for public Reddit research

## License

MIT — use it, fork it, ship it.

## Credits

Built on real Reddit growth experience, anti-AI-slop writing principles, and the Matrix agent company operating model.

---

<a id="中文"></a>

## 中文

一个干净、纯英文、可直接上架的 **Matrix 部门模板**，用于自动化 Reddit 增长、社区营销和线索挖掘 —— 由 AI Agent 驱动。

> 基于 [Matrix](https://matrix.build) — AI 公司操作系统。导入此部门即可快速添加 Reddit 营销能力。

### 你将获得什么

- 🔍 **Subreddit 调研** — 发现并评估目标用户聚集的社区
- 🎯 **社区匹配分析** — 按相关性、规则和推广风险评分
- 🧭 **线索挖掘** — 找到在问你的产品能解决的问题的潜在客户
- ✍️ **Reddit 原生文案** — 生成听起来像真人而非 AI 的帖子、评论和私信
- 🛡️ **反 AI 味审查** — 在任何内容公开发布前去除 AI 痕迹
- 📅 **发布计划** — 错峰发布排期，带冷却期管理
- ✅ **审批门控发布** — 所有公开操作需要你的明确批准
- 📊 **结果记录** — 追踪已发帖子、互动和证据

### 为什么需要它

大多数 Reddit 营销失败的原因要么是像垃圾信息，要么是像 AI。这个部门通过将真实的社区调研、自然文案和反 AI 味审查整合到一个流程中来解决这两个问题 —— 每个公开操作都有人工审批门控。

它不是发帖机器人。它是一个 AI 营销部门，负责调研、起草、审查和暂存 —— 然后等你批准后才发布。

### 安全准则

- 所有外部 Reddit 操作需要用户明确批准
- 不买号、不刷票、不刷 karma、不规避封禁
- 不冒充用户或隐瞒关联关系
- 冷却期管理防止过度发帖
- 每条公开文案都经过反 AI 味审查

### 环境要求

- [Matrix](https://matrix.build) 账号（用于完整的 Agent 公司集成）
- Matrix 中连接 Reddit 集成（用于发布操作）
- 公开 Reddit 调研无需 API 密钥

### 开源协议

MIT — 随意使用、fork、发布。
