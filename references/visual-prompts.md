# High-Dwell Visual Prompts & Design Specs

Every visual should earn 10 to 40 seconds of zoom-in dwell time. Never generate generic stock-photo illustrations or 3-word quote cards.

## Universal Design System (Editorial / Swiss Minimalist)
- **Canvas:** Off-white `#FAF9F5` or pure white `#FFFFFF` (optional dark mode `#0B0F17` for developer/GitHub data charts).
- **Primary Ink:** Slate/charcoal `#111827` or `#1E293B`.
- **Single Accent:** One crisp accent color (e.g., `#F26522` orange, `#2563EB` blue, or `#0F766E` teal). Do not use rainbow gradients or glowing neon AI clichés.
- **Typography:** Clean geometric sans-serif (Inter, Helvetica Neue, Plus Jakarta Sans) or editorial serif headline + crisp mono for metrics/tags.
- **Aspect Ratios:** `1:1` (`1080x1080`) for 2x2 matrices; `3:4` (`1080x1440`) or `4:5` (`1080x1350`) portrait for mobile-first infographics, checklists, and architecture blueprints (takes more feed real estate).
- **Punctuation Rule:** Zero em dashes (`—`) or en dashes (`–`) inside visual titles, subtitles, or labels. Use colons, commas, or slashes.
- **Clean Margins:** Keep generous padding (64px+) and zero cluttered badges. Only add a source credit line at the bottom when citing external data.

---

## Prompt Template 1: 2x2 Scatter / "Aura" Matrix (Single-File HTML or Image Gen)

```text
Make a viral 2x2 scatter chart as a clean single-file HTML page (1080x1080, ready to screenshot).

Question (bold headline): [e.g., "Where AI agent tactics actually sit"]
Topic: [topic]

1. Pick two sharp, debatable axes with short end labels:
   - X-axis: [left end] / [right end]
   - Y-axis: [bottom end] / [top end]
2. Plot 15 to 22 real, recognizable items with (x, y) scores from -10 to 10.
3. Make 2 to 3 placements opinionated enough that experts will debate them in the comments.
4. Styling:
   - White (#FFFFFF) or off-white (#FAF9F5) background, generous outer padding
   - Thin dark axes crossing cleanly at the center
   - Small, uniform dots with crisp non-overlapping labels
   - Subtle quadrant labels in the corners (muted gray)
   - Zero em dashes, zero clutter, zero stock icons
```

---

## Prompt Template 2: Failure-to-Fix Infographic (3:4 Portrait)

```text
Create a Swiss-minimalist 3:4 portrait editorial infographic (1080x1440).

Background: #FAF9F5 off-white paper tone.
Typography: Bold charcoal (#1E293B) headline + clean sans-serif body.
Accent color: One accent (#F26522 or #2563EB) for problem badges/numbers only.

Header:
- Small uppercase kicker: [CATEGORY / BENCHMARK]
- Bold headline (max 7 words): [e.g., "WHY CHECKOUT DROPS 40% ON MOBILE"]
- 1-line subtitle explaining the core gap (no em dashes).

Body (4 to 5 horizontal stacked cards separated by hairline borders):
Each row has:
- Left side: Numbered failure + concrete bad metric (muted red/orange tag)
- Right side: Specific architectural fix + concrete good metric (clean dark/green tag)

Footer: Small plain source line (if citing external studies). Generous margins, crisp vector-like alignment, zero clip art.
```

---

## Prompt Template 3: Top-N Data-Ranked Tier Leaderboard

```text
Create a high-density ranked tier leaderboard (1080x1350 portrait or 1080x1080 square).

Headline: [e.g., "Top 50 Open-Source AI Repos by GitHub Stars"]
Subtitle: [metric + date range + source, no em dashes]

Group real, verified items into clear tier rows:
- Tier 1 (No. 1): highlighted standalone row with exact figure
- Tier 2 (2-5)
- Tier 3 (6-10)
- Tier 4 (11-25)
- Tier 5 (26-50)

Use clean pill badges or compact typographic rows, uniform spacing, dark/light editorial contrast, and a tiny footer citing the exact dataset and date.
```

---

## Prompt Template 4: Architecture / System Blueprint Diagram

```text
Create a clean technical blueprint diagram (4:5 portrait, 1080x1350).

Background: #FAF9F5 (light mode) or #0B0F17 (dark mode).
Draw a crisp left-to-right or top-to-bottom pipeline with 3 to 5 numbered boxes:
01: [Input / Constraint]
02: [Core Processing / Model Layer]
03: [Verification / Guardrail Layer]
04: [Storage / Fallback / Output]

Use thin solid/dashed directional arrows, short 1-line technical captions inside each box, exact real metrics (latency, counts, retry behavior), and zero decorative illustrations.
```

---

## Prompt Template 5: Minimal Comparison Bar Chart

```text
Create an ultra-minimal comparison bar chart as single-file HTML (1080x1080 or 1080x1350).

- Off-white background (#FAF9F5)
- Bold short headline stating the takeaway (e.g., "Who actually keeps AI tools")
- 1-line subhead naming metric and timeframe
- 2 to 5 thick vertical or horizontal bars with large direct value labels (no legend box needed)
- Muted gray for baseline bars; single bold accent color for the standout bar
- Hairline bottom source attribution
- Massive breathing room, zero 3D effects, zero clutter
```
