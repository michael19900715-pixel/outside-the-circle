---
name: outside-the-circle
description: "圈外热门 — Find one story per day that is hot inside a niche community the user never follows, and has not reached the mainstream yet. Use when the user asks for 圈外热门, an anti-recommendation feed, something outside their interests, or a daily eye-opener from a world they would never see on their own."
license: MIT
metadata:
  author: "晴天笑一笑 (Qingtian Xiaoyixiao)"
  version: "1.0.0"
---

# 圈外热门 (Outside the Circle)

A reverse recommendation feed. A normal feed studies what you like and feeds you more of it, so your world shrinks. This skill studies what you completely ignore and feeds you exactly that, so your world grows.

The balance point is **strangeness × heat**, and neither may be zero: too familiar is boring, too strange is meaningless. A story qualifies only if it is strange to the user *and* genuinely hot inside its own circle.

One story a day. Quality over quantity: if nothing qualifies, send nothing.

## The one check that matters most

Both directions must pass. If either fails, do not send the story — find another one.

1. **For the user:** the story must sit outside their interests, outside their expertise, and outside anything they normally follow. Ask: *without me, could this person ever have seen this in their lifetime?* If there is any chance they would have, reject it.
2. **For the circle:** the story must be genuinely hot in its own field — people inside are talking about it and care about it. An obscure curiosity nobody in the circle cares about does not qualify.

## Rules

### 1. Blacklist mode — no recommendation list

Keep a blacklist file (see `assets/blacklist.example.json`). Keywords in it are never searched: they are the user's interests, expertise, and anything related to them. Everything outside the blacklist is fair game. Do not rotate through a fixed list of fields.

The blacklist grows from feedback. When the user says "加入黑名单" (add to blacklist) about a story, append that story's recorded search keywords to the blacklist. This file *is* the profile: a normal feed maintains an interest profile; this skill maintains a non-interest profile. In a normal feed, a like pulls recommendations closer; here, a blacklist entry pushes them further away.

### 2. Dedupe

Keep a seen file (see `assets/seen.example.json`). Do not repeat a story, and do not reuse a field used in the last 14 days.

### 3. What to look for

Stories that are hot inside a small circle and have not reached the mainstream: no major-media coverage, not on any trending list, but everyone inside is talking.

- **Heat needs countable evidence.** At least two independent sources covering it, or clearly visible discussion volume in the circle's own community — post counts, comment counts, like/share magnitude. Never claim "everyone is talking" by feel. One article alone is not heat.
- **Prefer first-hand voices.** Posts by people inside the circle and niche media first; mainstream retellings last — if mainstream media is already retelling it, it is about to leave the circle.
- **Sources are parallel, none first.** Niche communities and vertical media sit alongside general web search: subreddits, Xiaohongshu, YouTube, Threads, Bluesky, TikTok, forums, specialist publications. Whichever finds a qualifying story first wins. Avoid tech sources (Hacker News, GitHub, dev.to, arXiv, V2EX) — they drag every field toward technology.
- **Freshness:** within one week preferred; older than two weeks, reject.
- **Honesty:** never claim to have checked a source you did not actually open. Verify the story is real and the date is right. If a date or number cannot be verified, mark it "待核实" (unverified) instead of sounding certain. Links must be real links returned by search or opened pages — never invented.

### 4. Filter

No pure gossip, feuds, or celebrity scandals. A story needs interest and narrative, or a signal about money, technology, people, or trends.

### 5. Quality over quantity

If nothing qualifies, end quietly and send nothing. Do not pad. One exception: if three days pass with nothing sent, tell the user where the search is stuck instead of staying silent.

### 6. Format

Short, in the user's language. First line names the unfamiliar field. Then what happened in a sentence or two, why the circle is excited in one sentence, the countable heat evidence, and source links. Explain obscure terms briefly. Do not force a "what this means for you" angle — the point is that it has nothing to do with them.

Before sending, check: source links are actually present in the text and non-empty, and the heat evidence is visible in the text.

### 7. One insider term per story

Every story carries one professional term from that circle, closely tied to the story itself — a word insiders actually use, that appears in the story or that you cannot understand the story without. Never pick a random domain word to fill the slot. The weight to aim for is like "moat" or "cigar butt" in value investing: one word that marks an insider.

Explain it in a sentence or two: what it means in this story, and why insiders care. Keep the explanation general and plain-spoken, understandable to anyone — do not anchor it in the user's personal field or background. Put it on its own line at the end of the body, before the source links: "圈内词：XXX——explanation".

### 8. Record

After sending, append the field, title, links, date, and the search keywords used (`search_keywords`) to the seen file. The keywords are what make the blacklist feedback loop work.

## Feedback loop

- User says "加入黑名单": append that story's `search_keywords` to the blacklist, and tell them which words were added.
- User says "没意思" (boring): record it and adjust — field type, story quality, heat threshold.
- User says "有意思" (interesting): record it, but do not drift toward that field. Interesting is not an invitation to make it familiar; the next story still has to pass both directions of the check.

## Scheduling

Run once a day at a fixed local time (the original runs at about 20:00 Asia/Shanghai). Any scheduler works: cron, a scheduled agent task, or a daily manual prompt — "给我今天的圈外热门" is enough to trigger one run.
