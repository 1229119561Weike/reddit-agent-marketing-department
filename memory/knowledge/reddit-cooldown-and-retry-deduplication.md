---
title: Reddit cooldown and retry deduplication
confidence: H
tag: self
created: 2026-06-23
source: Generic cooldown and retry rules retained from Reddit operating memory.
---

Decision: When a Reddit cadence hits removal, moderation, rate-limit, or approval-backlog risk, pause the publishing loop and preserve the next safe gate instead of continuing to generate or publish new material.

Why: Reddit growth compounds through trust. Pushing through cooldowns or retry wakes can create duplicate posts, worsen removal risk, and bury the real blocker under more drafts.

Rules:
- If a wake or handoff appears to be a retry, inspect the thread or proof first. If a completed reply or published URL already exists, do not regenerate the same packet.
- If a post was manually published earlier than scheduled, treat the original later wake as a duplicate-prevention no-op unless a distinct next slice is due.
- If approval-ready drafts accumulate without user action, stop creating new candidates. Surface the oldest or highest-priority candidate as the single next decision.
- Resume new draft generation only after at least one existing candidate is approved, rejected, or replaced by the user.
- Treat cooldowns as conditions on completion: preparation can continue, but publishing criteria are not satisfied until the gate is reached and proof exists.
