# Reddit Agent Marketing Department

> 🌐 English | [中文](./README_CN.md)

A clean, English-only, marketplace-ready **Matrix department template** for automated Reddit growth, community marketing, and lead scouting — powered by AI agents.

> Built for [Matrix](https://matrix.build) — the AI Company OS. Import this department to instantly add Reddit marketing capabilities to your agent company.

---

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

1. Open [Matrix](https://matrix.build)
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
