<p align="center">
  <img src="./assets/icon.png" alt="Popstar icon" width="112" height="112" />
</p>

<h1 align="center">Popstar</h1>

<p align="center">
  <strong>An open-source Agent Skill for high-impression, zero-slop LinkedIn posts.</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-F26522.svg" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/works%20with-Antigravity%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Codex-1E293B.svg" alt="Supported Agents" />
</p>

<p align="center">
  Turn rough engineering notes, shipped milestones, or industry research into LinkedIn posts people actually finish, zoom into, and share.<br />
  Built from a workflow that drove <strong>200,000+ impressions across 4 posts</strong>.
</p>

---

## Install

### One command (recommended)

Works across macOS, Windows, and Linux for Claude Code, Cursor, Codex, GitHub Copilot, Windsurf, and any compatible Agent Skills client:

```bash
# Install into the current project
npx skills add OmkarPujeri/popstar

# Or install globally across all projects
npx skills add OmkarPujeri/popstar -g
```

### Manual / Antigravity install (no Node.js required)

```bash
# Antigravity (workspace-level)
git clone https://github.com/OmkarPujeri/popstar.git .agents/skills/popstar

# Antigravity (global)
git clone https://github.com/OmkarPujeri/popstar.git ~/.gemini/config/skills/popstar

# Open Agent Skills standard
git clone https://github.com/OmkarPujeri/popstar.git ~/.agents/skills/popstar
```

---

## Before vs. After

Same rough input: *"We fixed a mobile checkout drop-off caused by slow images and a 5-field form."* *(Illustrative example.)*

| Default AI Output (Before) | Popstar Output (After) |
| --- | --- |
| 🚀 **Let's dive in!** In today's fast-paced world, checkout optimization is **pivotal**.<br><br>It's not just about speed — it's about *trust*. We noticed mobile users dropping off, so we leveraged a seamless, game-changing approach:<br><br>✅ Faster images<br>✅ Simpler forms<br>✅ Better UX<br><br>Read that again. Let that sink in. 👇<br><br>Check out our site to learn more: `https://example.com` | Mobile checkout was losing 40% of buyers before payment.<br><br>We blamed the payment gateway for 3 weeks. Two smaller bottlenecks were actually killing conversion:<br><br>1. Uncompressed product thumbnails added 3.2s on 4G.<br>Compressing to WebP cut first paint to 0.9s.<br><br>2. Asking for 5 fields upfront broke thumb flow.<br>Dropping to email + address lifted completion by 22%.<br><br>Which step in your checkout loses the most mobile buyers?<br><br>*(Visual brief: 3:4 Before/After funnel bar chart. Link moved to first comment.)* |

*Gone in the After: em dashes, "Let's dive in", "not just X, it's Y", emoji bullets, "pivotal / game-changing", "Read that again", and in-body links.*

---

## Why Popstar?

Most AI LinkedIn drafts look identical: em dashes everywhere, fake epiphanies, "it's not X, it's Y" contrasts, and one-line broetry. Readers scroll right past, and feeds penalize obvious AI copy.

Popstar fixes the system instead of polishing adjectives:

| Layer | What Popstar Does |
| --- | --- |
| **Topic + Packaging** | Engineers the first two lines for the `...more` click using a **Curiosity Gap** and a verified **Authority Anchor**. |
| **6-Step Slippery Slide** | Structures every line to pull readers into the next with zero throat-clearing. |
| **6 High-Dwell Formats** | Rotates `failure-to-fix`, `2x2-matrix`, `top-n-tiers`, `image-cta-lead-magnet`, `minimal-bar-chart`, and `borrow-a-giants-numbers`. |
| **Visual Blueprints** | Generates study-worthy HTML/SVG and infographic specs instead of generic quote cards. |
| **Anti-Slop Filter** | Strips em dashes, AI buzzwords, Unicode bold, broetry, and external links from the main body. |
| **Growth Spy (`<5K`)** | Reverse-engineers small breakout accounts instead of imitating 500K-follower mega-accounts. |

---

## Quick Start

### 1. Ask your agent to draft or audit

```text
Turn this rough note about our checkout speed optimization into a failure-to-fix LinkedIn post with a visual brief.
```

```text
Build a spicy 2x2-matrix LinkedIn post mapping 16 AI agent tactics by accuracy vs repeatability.
```

```text
Audit this LinkedIn draft against Popstar's 7 principles and strip every AI tell.
```

```text
Run a Growth Spy breakdown for B2B devtools creators under 10K followers.
```

### 2. Add your own context (optional, 2 minutes)

Copy [`templates/context.example.md`](./templates/context.example.md) into your workspace as `context.md` and fill in your audience, voice, verified proof numbers, and topic restraints. Popstar reads it automatically so every post stays grounded in facts you actually have.

> **Tip:** Add `context.md` to your `.gitignore` if your workspace is public.

---

## What Popstar Outputs

Every writing request returns a clean, copy-paste-ready package:

1. **Post Copy** — plain text, mobile-formatted (max 4 lines per block), zero em dashes, zero external links in body.
2. **First Comment** — optional comment holding any external link or soft follow-up so main reach stays intact.
3. **Visual Brief / HTML Concept** — `1:1` or `3:4` / `4:5` portrait Dwell Anchor spec ready to render or screenshot.
4. **Why This Works** — 2 to 3 crisp bullets naming the hook mechanic, format, and proof anchor.

---

## Repository Structure

```text
popstar/
├── SKILL.md                        # Entry point: workflow, 6-step blueprint, 7-point scorecard
├── assets/
│   └── icon.png                    # Repository icon
├── references/
│   ├── principles.md               # 7 LinkedIn writing principles + public B2B benchmarks
│   ├── formats.md                  # 6 high-dwell formats + X (Twitter) adaptation notes
│   ├── visual-prompts.md           # Copy-paste HTML/image specs for charts, grids & diagrams
│   ├── anti-slop.md                # Read-Aloud Test, hard bans, mobile rules & 50-pt score
│   └── growth-spy.md               # <5K breakout reverse-engineering + simple feedback log
├── templates/
│   └── context.example.md          # Plug-and-play voice, ICP & proof anchor template
├── README.md
└── LICENSE
```

Popstar uses **progressive disclosure**: `SKILL.md` stays lightweight, and your agent only reads the specific file in `references/` needed for your current task.

---

## Frameworks & Credits

Popstar synthesizes publicly shared copywriting and creator research into one reusable skill:

- **Slippery Slide** copywriting principle coined by **Joe Sugarman**
- **7 LinkedIn Writing Principles** & Slippery Slide post structure popularized by **Christian Di Bratto** (`@dibratto`)
- **2x2 Scatter Chart**, **Top-100 Tier Leaderboard**, and **Growth Spy (`<5K`)** format breakdowns shared by **`@insightsbyabheet`** and source creators cited in `references/`
- **Anti-slop editing** inspired by WikiProject AI Cleanup's signs of AI writing and **Hardik Pandya's** `stop-slop`

---

## Contributing

PRs are welcome for new high-dwell format specs, updated public benchmarks (with sources), or sharper anti-slop rules. Keep everything generic, verifiable, and free of hardcoded personal paths.

## License

MIT License. See [LICENSE](./LICENSE).
