# Outside the Circle · 圈外热门

**A reverse recommendation feed.** A normal feed studies what you like and feeds you more of it, so your world shrinks. Outside the Circle studies what you completely ignore and feeds you exactly that, so your world grows.

One story a day: something hot inside a niche community, not yet in the mainstream. The balance point is **strangeness × heat**, and neither may be zero — too familiar is boring, too strange is meaningless. Quality over quantity: if nothing qualifies, nothing is sent that day.

[中文说明在下面](#圈外热门中文说明)

## How it differs from a normal feed

|  | Normal feed | Outside the Circle |
| --- | --- | --- |
| Optimizes for | Time spent | Surprise |
| Profile it maintains | Your interests | Your non-interests (the blacklist *is* the profile) |
| A like / feedback | Pulls recommendations closer | "Add to blacklist" closes that direction and pushes them further away |
| Where it looks | Fields you follow | Everything outside the blacklist — no recommendation list |

## The one check that matters most

Both directions must pass. If either fails, the story is not sent:

1. **For you:** it must sit outside your interests, outside your expertise, and outside anything you normally follow. Without AI, could you ever have seen this in your lifetime? If there is any chance you would have, it is rejected.
2. **For the circle:** it must be genuinely hot in its own field — insiders are talking about it and care about it, not an obscure curiosity nobody cares about. Heat needs countable evidence: at least two independent sources, or clearly visible discussion volume in the circle's own community. One article alone is not heat.

## Install

This is an [Agent Skill](https://agentskills.io) (the open `SKILL.md` standard — works with Claude Code, Codex, and any agent that supports it).

```bash
# Option 1: install with skills.sh
npx skills add michael19900715-pixel/outside-the-circle

# Option 2: copy manually
git clone https://github.com/michael19900715-pixel/outside-the-circle.git
cp -r outside-the-circle/skills/outside-the-circle ~/.claude/skills/
```

Then ask your agent: **"Give me today's Outside the Circle."** For a daily story, put it on a schedule (the original runs at about 20:00 every day).

Before first use, write everything you follow, know well, or are connected to into the blacklist (template in `skills/outside-the-circle/assets/blacklist.example.json`) — the sharper the blacklist, the further away the stories land.

## One insider term per story

Every story carries one professional term from that circle, closely tied to the story itself, with a short plain-language explanation anyone can follow — the weight of "moat" or "cigar butt" in value investing: one word that marks an insider. It must be real insider jargon directly related to the story, never a random domain word to fill the slot. You finish each story knowing what happened, plus one piece of that world's language.

## Feedback loop

- Say **"add to blacklist"**: that story's search keywords join the blacklist and that direction closes.
- Say **"boring"**: the selection adjusts — field type, story quality, heat threshold.
- Say **"interesting"**: noted, but it does not drift toward that field. Interesting is not an invitation to make it familiar; the next story still has to pass both directions of the check.

## Repository layout

```
outside-the-circle/
├── README.md
├── LICENSE
├── skills/
│   └── outside-the-circle/
│       ├── SKILL.md            # the skill itself (rules, check, format)
│       └── assets/
│           ├── blacklist.example.json
│           └── seen.example.json
└── examples/
    └── sample-output.md        # what a real story looks like
```

## Origin

Created in December 2026 by 晴天笑一笑 (Qingtian Xiaoyixiao) together with his AI partner Flora. It started from a circulating prompt — "write me an article every day, any topic, something you guess I don't know" — but AI-invented content can be useless, so it became real things happening in the real world: blacklist mode + genuinely hot inside the circle + not yet mainstream + one a day.

## License

[MIT](LICENSE)

---

# 圈外热门（中文说明）

**一个反方向的推荐流。** 正向推荐研究你喜欢什么，就喂你更多同类，世界越喂越小；圈外热门研究你完全不关心什么，专挑那些喂你，世界越喂越大。

每天一条：只在某个小圈子里热门、还没进公域的事。陌生度 × 热度，两个都不能是零——太熟悉会无聊，太陌生会无感，所以必须陌生、且在它自己的圈子里真热。宁缺毋滥，没够格的当天不发。

## 它和普通推荐有什么不同

|  | 正向推荐 | 圈外热门 |
| --- | --- | --- |
| 优化目标 | 停留时长 | 意外度 |
| 维护的画像 | 兴趣画像 | 非兴趣画像（黑名单就是它的画像） |
| 点赞/反馈 | 把推送拉近 | 说“加入黑名单”是把那个方向关掉，推送被迫走远 |
| 选材 | 你关注的领域 | 黑名单以外的一切领域，没有推荐清单 |

## 最重要的一条自检

两个方向都要过，缺一个都不发：

1. **对你**：这条必须在你的兴趣圈、能力圈之外，你平时完全不会关注。没有 AI，你这辈子有没有可能自己看到？只要有可能，就不发。
2. **对那个圈子**：这条必须在它自己的领域里真有热度，圈内人都在聊、都在乎——不是没人关注的冷门琐事。热度要有可数凭据：至少两个独立来源，或圈内社区看得见的讨论量（帖子数、评论数、点赞量级），不凭感觉说“都在聊”。

## 安装

这是一个 [Agent Skill](https://agentskills.io)（`SKILL.md` 开放标准，Claude Code、Codex 等支持该标准的 agent 都能用）。

```bash
# 方式一：用 skills.sh 安装
npx skills add michael19900715-pixel/outside-the-circle

# 方式二：手动复制
git clone https://github.com/michael19900715-pixel/outside-the-circle.git
cp -r outside-the-circle/skills/outside-the-circle ~/.claude/skills/
```

装好后对你的 agent 说：**“给我今天的圈外热门”**。想每天自动收到，就给它设一个每日定时任务（原版每天约 20:00 发一条）。

第一次用之前，把你关注、擅长、与你有关的一切关键词写进黑名单（模板在 `skills/outside-the-circle/assets/blacklist.example.json`）——黑名单越准，推送离你越远。

## 每条带一个圈内词

每条推送附带一个与新闻密切相关的圈内专业词，附精炼解释，解释用谁都懂的大白话、不绑个人背景——就像价值投资圈的「护城河」「捡烟蒂」，一个词就知道是行家。词必须是圈内人真在用的行话、和新闻直接相关，不能随便挑个领域词汇凑数。看完一条，不光知道发生了什么，还顺手学会那个圈子的一句行话。

## 反馈回路

- 说 **“加入黑名单”**：那条的搜索关键词进黑名单，那个方向以后关掉。
- 说 **“没意思”**：调整选法（领域类型、故事性、热度门槛）。
- 说 **“有意思”**：记下来，但不往那个方向靠——有意思不是把它变熟悉的邀请，下一条照样要过双向自检。

## 仓库结构

```
outside-the-circle/
├── README.md
├── LICENSE
├── skills/
│   └── outside-the-circle/
│       ├── SKILL.md            # skill 本体（规则、自检、格式）
│       └── assets/
│           ├── blacklist.example.json
│           └── seen.example.json
└── examples/
    └── sample-output.md        # 一条真实推送长什么样
```

## 来历

2026 年 12 月，晴天笑一笑和他的 AI 伙伴 Flora 一起创造。起点是一句流传的提示词——“以后你每天给我写一篇文章，题材不限，写你猜我可能不知道的东西”——但 AI 编的内容可能不实用，于是改成真实世界正在发生的事：黑名单模式 + 圈内真热 + 未进公域 + 一天一条。

## License

[MIT](LICENSE)
