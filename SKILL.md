---
name: popstar
description: >-
  Write high-impression LinkedIn posts (and optional X adaptations) using the
  7 LinkedIn Writing Principles, the 6-step Slippery Slide blueprint, value-dense
  Dwell Anchor visual specs, and strict anti-slop editing rules. Use when the
  user asks to write, rewrite, audit, or package a LinkedIn post, founder post,
  company page post, carousel, 2x2 matrix, Top-N tier leaderboard, or lead
  magnet post.
license: MIT
metadata:
  version: "1.0.0"
---

# Popstar

High-impression, zero-slop LinkedIn post engine.

Turn rough ideas, shipped milestones, engineering lessons, or research into LinkedIn posts people read all the way through, zoom into, and share.

No fluff templates. No AI-sounding prose. No begging for engagement.

## Quick Setup (Personal Context)

Before writing, look for a user context file in the workspace (for example: `context.md`, `company-context.md`, `.agents/product-marketing.md`, or a custom brand doc).
If one exists, read it first and ground every number, story, and restraint rule in those verified facts. Never invent metrics, revenue, user counts, or credentials.

If no context file exists, copy or suggest [templates/context.example.md](./templates/context.example.md) for recurring use, or ask only for the missing inputs:
1. **Who is speaking & who reads it** (personal founder profile vs company page; target reader / ICP).
2. **Core idea or raw fact** (what changed, broke, shipped, or got tested).
3. **One concrete proof anchor** (exact time, money, volume, dataset size, or shipped artifact).
4. **Optional visual or CTA** (diagram/chart to attach, or link to place in the first comment).

## Core Workflow

### Step 1: Pick Topic + Packaging (80% of the work)
Before drafting a single line, confirm:
- **Topic:** Solves a real curiosity, frustration, or decision your target reader already cares about.
- **Packaging:** Pairs a **Curiosity Gap** hook (earns the `...more` click) with an **Authority Anchor** (exact number, dataset, money, time, or shipped proof).
- **Format:** Pick the best fit from [references/formats.md](./references/formats.md):
  1. `failure-to-fix` (sharp breakdown of what broke and the exact fixes)
  2. `2x2-matrix` (debatable axes + 13 to 25 recognizable items that spark comments)
  3. `top-n-tiers` (data-ranked tier leaderboard people save as a reference)
  4. `image-cta-lead-magnet` (pure-value copy, optional CTA placed inside the visual)
  5. `minimal-bar-chart` (one surprising data gap visualized cleanly)
  6. `borrow-a-giants-numbers` (public contrast from a household company vs its leader or peer)

### Step 2: Draft Using the 6-Step Slippery Slide
Read [references/principles.md](./references/principles.md) when you need detailed examples or benchmarks. Follow this flow for narrative and tactical posts:
1. **Credibility + Reader Signal:** State specific proof or scale so the right reader stops scrolling.
2. **What Changed (Pattern Interrupt):** Name a concrete shift, mistake, or surprising finding.
3. **Coined Mechanism:** Give the core idea a short, memorable label in quotes (optional, only if natural).
4. **Stakes for the Reader:** Explain why the old habit is quietly failing right now.
5. **Bridge Question:** Voice the reader's exact next question ("So how do you actually fix it?").
6. **Tactical Payoff:** Deliver every single item promised in the hook, with concrete numbers and zero filler.

### Step 3: Pair With a High-Dwell Visual Anchor
Pretty graphics with three generic words get scrolled past. Whenever the post benefits from an attachment, generate a matching visual brief (or single-file HTML/SVG ready to screenshot) using [references/visual-prompts.md](./references/visual-prompts.md).

### Step 4: Run the Anti-Slop & Mobile Formatting Pass
Apply every rule in [references/anti-slop.md](./references/anti-slop.md):
- **Four-Line Rule:** Max 4 lines per paragraph block on mobile. Group parallel items in a clean list. No Unicode bold/italics. No one-sentence-per-line "broetry."
- **Zero AI Tells:** No em dashes (`—`) or en dashes (`–`) anywhere in post copy or visual text. No "it's not X, it's Y" contrasts. No "delve / pivotal / testament / game-changer / leverage / in today's fast-paced world."
- **Link Hygiene:** Keep external links out of the main post body. Put any link in a ready-to-paste `First Comment`.
- **Read-Aloud Test:** Cut any line you would never say out loud to a smart peer on a call.
- **Payoff Contract:** If the hook promises 5 fixes, deliver 5 real fixes.

### Step 5: Pre-Publish Scorecard (Check Before Returning)
Verify all 7 checks pass. If any fails, revise before outputting:

| Check | Pass Criteria |
| --- | --- |
| Curiosity Gap | Lines 1-2 create tension and hold back the how/why/number until after `...more` |
| Authority Anchor | Includes at least one specific, verified number, time, volume, or shipped detail |
| Slippery Slide | Every sentence earns the next; zero skippable throat-clearing |
| Four-Line Rule | Every block <= 4 mobile lines; zero broetry; zero Unicode styling |
| Dwell Anchor | Visual (if attached) is worth zooming into and studying, not a generic quote card |
| Payoff Contract | Body delivers 100% of what line 1 promised |
| Read-Aloud Test | Zero em dashes, zero AI buzzwords, zero links in body, sounds like a real human |

## Output Format

Return a clean, copy-paste-ready package:
1. **Post Copy** (plain text, mobile-formatted, ending with a natural discussion question and optional relevant hashtags if the user uses them).
2. **First Comment** (optional, holds any external link or soft CTA so main reach stays intact).
3. **Visual Brief / HTML Concept** (if attaching a Dwell Anchor: exact headline, axes/items/data, color palette, and aspect ratio: `1:1` or `3:4` / `4:5` portrait).
4. **Why This Works** (2 to 3 crisp bullets naming the hook mechanic, format, and proof anchor; skip generic praise).

## Reverse-Engineering Mode (Growth Spy)

If the user asks what topics or formats are working in their niche, read [references/growth-spy.md](./references/growth-spy.md) and reverse-engineer small breakout accounts (under 5K to 10K followers) instead of copying 500K-follower mega-accounts.
