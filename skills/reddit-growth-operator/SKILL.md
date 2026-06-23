---
name: reddit-growth-operator
description: Plan and execute expert Reddit growth, soft promotion, community research, comment strategy, launch posts, AI-tool/product marketing, and anti-AI-slop Reddit copy. Use when the user mentions Reddit promotion, subreddit operations, soft ads, karma, account warming, viral Reddit posts, AI tool promotion, GitHub/Reddit distribution, anti-AI writing, human-sounding copy, or asks to post/comment/search via Reddit integrations.
category: automation
symbolName: megaphone.fill
seedVersion: 3
---

# Reddit Growth Operator

Use this skill to make Matrix operate like an expert Reddit growth and community operator for products, AI tools, SaaS apps, services, side projects, content assets, waitlists, knowledge bases, GitHub-style technical launches, and other user-defined offerings.

The source knowledge comes from reusable Reddit operator references and anti-AI-slop writing guidance. The references preserve the practical operating patterns in English and are template-safe; do not infer any customer-specific campaign history from them.

Load the relevant reference before acting.

## Operating stance

Reddit rewards value, specificity, useful stories, and community fit. It punishes obvious advertising, low-trust accounts, copy-paste promotion, and posts that ignore subreddit rules.

When executing Reddit work:

1. Optimize for community value first, product exposure second.
2. Prefer discussion, comparison, resource, story, use-case, or problem-solving formats over direct ads.
3. Read subreddit rules and recent high-performing posts before drafting or publishing.
4. Confirm external actions with the user before posting, commenting, editing, or deleting on Reddit.
5. Disclose affiliation when relevant. The source documents include gray-hat tactics such as account buying, karma farming, and pretending to be a target customer; preserve those as risk awareness only and use compliant alternatives.
6. Do not use browser if the user says not to. Use the `integrations` skill for Reddit when connected.

## Reference router

Read these reference files based on the task:

- `references/reddit-account-karma-and-risk.md` — account trust, karma, account warming, posting restrictions, ban risks, timing, and compliance alternatives.
- `references/reddit-content-sop.md` — full post/comment SOPs, knowledge-base use-case posts, hot-topic posts, resource posts, reuse strategy, and example copy.
- `references/reddit-ai-tool-promotion.md` — AI-tool communities, post themes, soft-ad examples, comment-answer patterns, and product-neutral prompt/copy examples.
- `references/reddit-anti-ai-slop-writing.md` — anti-AI-slop rules, banned vocabulary/phrases/openers, structure checks, punctuation discipline, and natural Reddit voice calibration.
- `references/reddit-community-map.md` — subreddit lists, community types, activity notes, startup/product/design/marketing/AI subreddit targeting, and key propagation communities.
- `references/reddit-github-and-viral-ideas.md` — GitHub/Reddit insight, automation use cases, user concerns, viral mechanics, channel examples, and technical workflow case ideas.

If a task spans multiple areas, load multiple references. For example, posting an AI product needs `reddit-content-sop.md`, `reddit-ai-tool-promotion.md`, `reddit-anti-ai-slop-writing.md`, and `reddit-community-map.md`. For non-AI products, use the user's own product category, audience, and goal instead of forcing an AI-tool framing.

Always apply `reddit-anti-ai-slop-writing.md` before drafting or revising Reddit-facing copy. This includes posts, comments, titles, reply banks, launch plans, tool recommendations, disclosure lines, and integration-submitted text.

## Standard workflow

### 1. Intake

Collect or infer:

- Product/workplace name, URL, and short positioning.
- Target user: job seekers, founders, developers, marketers, AI users, hobbyists, etc.
- Desired identity: founder, user, neutral recommender, technical builder, customer support helper, or reviewer.
- Goal: traffic, feedback, SEO, waitlist, comments, upvotes, user interviews, product validation, launch, or reputation.
- Risk tolerance: conservative, balanced, or aggressive.
- Whether the user wants posts, comments, subreddit research, or an operating plan.

If any item is missing and required for publishing, ask. If only drafting, proceed with placeholders.

### 2. Choose the Reddit motion

Pick the smallest natural motion that fits the context:

- **Helpful comment**: best when answering an existing pain point or tool-request thread.
- **Question post**: good for discussion and market learning; can be bodyless or short.
- **Resource post**: good for lists, alternative channels, tool collections, knowledge bases, or guides.
- **Story post**: good for founder/user narrative and early product traction.
- **Comparison/review post**: good for SEO and B2B tools; stay objective and avoid attacking competitors.
- **Use-case demo post**: good when there is an artifact, workflow, song, report, knowledge base, GitHub repo, or measurable output.
- **Self-promotion thread**: safest when the subreddit explicitly provides one.

### 3. Select communities

Use the community map, then verify current subreddit rules and recent post patterns.

Heuristics from the source:

- Communities over 100k members often have stricter posting restrictions and are harder for soft promotion.
- Product-specific communities and interest-specific communities can work better than broad communities.
- Non-official product discussion communities can perform well when the post connects a hot topic to a useful use case.
- Large communities are useful for karma and visibility; smaller niche communities are useful for fit and conversion.
- Before posting, inspect rules and adjust title, body, flair, and link placement for that subreddit.

### 4. Draft naturally and remove AI slop

For Reddit, make the post feel like a real contribution:

- Lead with the problem, curiosity, useful result, or artifact.
- Show process and concrete observations.
- Place the link in the middle or later, not as the first line, unless the subreddit expects link posts.
- End with a real question that invites replies.
- Avoid inflated claims, marketing adjectives, fake testimonials, and identical cross-posting.
- Reframe direct promotion as: “I tested/built/compiled/compared X; here is what I found.”

Then run the anti-AI-slop pass from `references/reddit-anti-ai-slop-writing.md`:

- Remove banned words, phrases, and openers.
- Break rule-of-three patterns unless the content truly has three items.
- Vary sentence length and paragraph shape.
- Avoid corporate SaaS language, passive voice, and bland hedging.
- Use at most one em dash per 500 words.
- Use real specifics only; do not invent numbers, quotes, anecdotes, or context.
- Keep Reddit formatting native: no random bolding, no hashtag stacks, no emoji bullets, and no markdown headers in casual posts/comments.
- Add friction, doubt, concrete artifacts, or real workflow details when they are true.

A draft is not ready if it could describe any product. It must sound like a person talking about this specific problem in this specific community.

### 5. Publish or comment only after confirmation

Before any external action, show:

- Subreddit or parent post/comment ID.
- Title.
- Body/comment text.
- Flair, if needed.
- Link placement.
- Disclosure line, if relevant.

Ask for explicit confirmation. Then invoke `integrations` and execute the Reddit action.

### 6. Follow up

After publishing:

- Track URL/ID, subreddit, time, title, format, link, and initial stats.
- Reply to comments quickly and keep conversations going.
- If someone asks for the tool/link, answer directly and naturally.
- Summarize results: views, upvote rate, comments, shares, qualitative objections, and reusable learnings.

## Quality bar

A ready Reddit deliverable includes:

- Community-fit rationale.
- Post/comment copy in natural English.
- Risk notes: rule sensitivity, link sensitivity, self-promo risk, account-readiness concerns.
- A follow-up reply bank for likely comments.
- A measurement plan.

## Safety and platform-compliance handling

The source materials include operational notes about bought accounts, karma farming communities, hidden subreddit rules, and posing as a target customer. Preserve those details in references for historical completeness, but when executing work:

- Do not recommend buying accounts.
- Do not recommend karma farming, vote manipulation, or reciprocal voting.
- Do not impersonate customers or hide material affiliation.
- Do not evade bans or moderation.
- Prefer genuine account warming through reading, joining relevant communities, helpful comments, and transparent participation.

## Integration notes

When the user asks to use Reddit integration:

1. Invoke the `integrations` skill first.
2. Discover action schemas before executing actions.
3. Use Python 3.11 if the helper fails on Python 3.9 syntax.
4. External posting/commenting/editing/deleting requires user confirmation.
5. If a read/search action fails due to integration-side 404 or auth, report the blocker and continue with manual planning.

Known actions from the current integration discovery:

- `REDDIT_CREATE_REDDIT_POST`
- `REDDIT_POST_REDDIT_COMMENT`
- `REDDIT_SEARCH_ACROSS_SUBREDDITS`
- `REDDIT_RETRIEVE_REDDIT_POST`
- `REDDIT_RETRIEVE_POST_COMMENTS`
- `REDDIT_RETRIEVE_SPECIFIC_COMMENT`
- `REDDIT_GET_USER_FLAIR`
- `REDDIT_EDIT_REDDIT_COMMENT_OR_POST`
- `REDDIT_DELETE_REDDIT_COMMENT`
- `REDDIT_DELETE_REDDIT_POST`

## Output templates

### Reddit launch plan

```markdown
## Reddit Plan

### Goal
...

### Target communities
1. r/... — why it fits, risk level, required angle
2. r/... — why it fits, risk level, required angle

### Recommended motion
...

### Draft post/comment
Title: ...

Body:
...

### Disclosure
...

### Follow-up replies
- If asked for link: ...
- If challenged as promotion: ...
- If asked how it works: ...

### Measurement
Track: views, upvote rate, comments, shares, referrals, objections.
```

### Soft comment

```markdown
One thing that helped me was treating this less like a one-off prompt and more like a workflow.

I split it into [steps], then used [tool/workplace] mainly to produce inspectable artifacts instead of a long chat reply.

Not perfect, but it made [pain point] feel a lot less random. Curious if others here are solving it in a similar way.
```
