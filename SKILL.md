---
name: frontend-design-standards
description: "Anti AI-slop web design rules; verify rendered pages."
version: 1.0.0
author: Hermes Agent (rules adapted from Google Gemini's gemini-frontend-design skill, Apache-2.0)
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [design, frontend, css, ui, anti-slop, web, checklist, typography, gemini]
    related_skills: [claude-design, popular-web-designs, sketch, design-md, astro-tailwind-v4]
    source: https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design
---

# Frontend Design Standards (anti "AI slop")

## When to Use

- Building, redesigning, or restyling a web page, landing page, dashboard, or HTML artifact.
- Reviewing an existing page/UI for "AI feel" before shipping or after a design complaint.
- Load alongside the project's own theming skill (e.g. `astro-tailwind-v4` for gddla-main).

**中文摘要**：規則出自 Google Gemini 團隊開源的 `gemini-frontend-design`（Apache-2.0）。核心論點是「每個模型都有自己的慣性」，所以 AI 生的網站個個都差不多。五個最常見的 AI 味：(1) 米色／奶白＋磚紅 terracotta、(2) 深灰底＋霓虹紫光、(3) 50/50 分割式 hero 模板、(4) 標題上方的小 eyebrow/kicker 標籤＋膠囊 badge＋底部 3-4 欄數據條、(5) 按鈕牆＋卡片包卡片＋裝飾性 01/02 編號與假 LIVE 燈。方向：先鎖定一個明確的視覺觀點，讓 typography／比例／色彩／圖像／動態 承載體驗，交付前必須實際渲染截圖自行檢查。

Verbatim upstream text: `references/gemini-frontend-design-upstream.md`.

Core stance: commit to one unmistakable visual point of view drawn from the **subject**, not from category reflexes; sustain the same craft from the first screen to the footer; **verify the rendered page visually before finishing** — never ship from code inspection alone.

## 1. Palette & direction

- Honor an explicit style request from the user, or the project's established design language. The anti-cliché rules apply only when the aesthetic is genuinely open.
- Draw palette, contrast, and layout rhythm from the subject's real materials, environment, audience.
- **Avoid the two reflex defaults**: warm beige/cream + rust/terracotta (the AI answer to "artisanal", "craft", "food", "warm", or any vintage decade) and dark slate with a neon purple glow. Unless the brief asks for them, explore: bold chromatic color-blocking; deep roast / forest / ink / marine darks; cool architectural stone or silver; sunlit pastels; crisp gallery light.
- Existing codebase: respect its framework and tokens. Starting fresh: define tokens (`:root` vars or Tailwind `@theme`) for page bg, secondary surface, primary text, muted text (WCAG AA 4.5:1), and **one** deliberate accent. Extra colors only for real semantic/interactive state.
- Desktop nav on a single compact line; the brand wordmark/masthead visibly stronger than menu links. Hero-led pages: hero bleeds to `y = 0` behind a borderless header; once scrolled, the fixed header gets clean surface separation.

## 2. Typography discipline

- **At most 2 font families** project-wide (1 versatile sans across weights, or a purposeful 2-font pairing). No third monospace font for prices/timers/counts — use `font-variant-numeric: tabular-nums`.
- Pick typefaces that fit the subject; do not default every creative or consumer brief to "display serif + generic sans". Geometric, neo-grotesk, and expressive sans display faces are often stronger primaries.
- **At most 3 font sizes across the page body** (e.g. `--text-heading` / `--text-body` / `--text-sm`). Differentiate subheads, buttons, labels with weight / family / color, not extra `20-24px` steps. A 4th compact step only for an explicitly requested dense dashboard or data table.
- **Exempt from the 3-size limit**: above-the-fold hero display type and the navbar brand wordmark — give those architectural scale.
- Never place text smaller than `13px` (`0.8125rem`) above the fold.
- Body prose and body bullet lists at one consistent scale — no oversized `.lead` paragraph above smaller ones, no shrunken body bullets. Body prose `<= 65ch`; sentence case for UI labels and table headers (no tracked-out ALL CAPS micro-labels); display tracking `-0.02em` to `-0.05em`.

## 3. Opening screen

- **Skip the hero when immediacy is the point**: news front pages, blogs, dashboards, analytics consoles, docs, search/directory indexes, utility tools, minimalist resumes/CVs open **directly into live content**. Never push articles, controls, or data below a `100vh` marketing banner.
- **When a hero is earned** (brands, products, storefronts, events, portfolios, long-form stories), abandon the `50/50` split template: no left-aligned H1 + paragraph + button + underlined link + rule + 3-4 bottom stat columns beside a right media box. Let headline and lead visual command the full width or depth of the viewport.
- Hero copy razor-sharp so scale can lead: display type `clamp(3.5rem, 7.5vw, 8rem)` with `0.9-1.0` line-height, or full-bleed imagery; **at most 1-2 supporting lines (`<= 25` words)** and one primary action; never a bottom KPI/spec strip or divider row.
- Spatial directions (adapt, combine, or invent — never assign mechanically by business type): centered monumental headline over a wide interactive stage (headline spanning `70%-92%`); full-bleed photographic/living-canvas takeover from `top: 0`; layered depth with a cutout subject in front of oversized lettering; wall-to-wall poster typography over chromatic blocking or diagonal tension.
- Expressive hero motion is fine (staggered word entrance, `<svg><textPath>` ribbons, variable weight/tracking) as long as the headline renders legible at rest (**never stuck at `opacity: 0`**) and honors `prefers-reduced-motion`.
- Sustain the ambition below the fold: vary pacing across full-bleed stages, interactive tools, asymmetric editorial splits, focused reading moments — not generic three-column card rows after screen one.

## 4. Imagery & motion

- Where imagery earns its place and an image tool exists (`image_generate`), generate **one unique visual per item**, saved in-project with project-relative paths. No image tool: bespoke inline SVG, CSS/Canvas, or user assets — never guess external URLs or hardcode machine-local paths.
- Match the generated aspect ratio (`16:9` / `4:5` / `3:2` / `1:1`) to the CSS container; keep lighting and palette consistent across the set; 1-3 plain sentences grounded in the subject's domain. For full-bleed hero photography or cutouts, compose clean negative space or crisp figure-ground separation so overlaid type hits WCAG AA **without** muddy full-screen dark scrims.
- Scroll motion where it elevates the story (pinned stages, scroll-linked reveals via `animation-timeline` / `requestAnimationFrame`), sized for laptop and mobile. Keep scrolling native on utility tools, news feeds, recipes, data views, sidebar nav.
- Transitions brisk: `140ms-240ms`, smooth ease-out (`cubic-bezier(0.22, 1, 0.36, 1)`), never `ease-in`, never `transition: all` / `transition-all`. Animate `transform` / `opacity` / `clip-path`; no idle bobbing loops; honor `@media (prefers-reduced-motion: reduce)`.

## 5. UI & copy patterns to avoid

- **No pre-heading eyebrows, decorative chips/badges, or hero spec strips**: sections start directly with `<h1>`/`<h2>`. No `.eyebrow`/`.kicker` or ALL-CAPS kickers above headings, no `"Location · Batch · Status"` lines, no decorative non-interactive badges/chips/category tags of any shape (capsule or square) above headings, over images, or in cards, no 3-4 column stat/metadata bar under the hero. Bordered/capsule shapes are reserved for interactive controls (or genuine status cells in data tables/API refs).
- **No button walls, no nested card cages**: at most one primary CTA button per marketing/content section (no automatic second underlined or ghost button unless the workflow truly needs two actions). Mode/size/filter/setting choices use non-button controls — segmented toggle, tabs, radios, switches, `<select>`, direct canvas interaction. Group with whitespace, `1px` dividers, or surface tint, not cards inside cards.
- **No decorative numbering or fake telemetry**: no `01` / `02` / `[ 01 / 04 ]` / Roman heading prefixes unless steps are a genuine sequence; no synthetic `LIVE` dots, `SCROLL` cues, or rotated edge text.
- **Direct, customer-facing copy**: state plainly what it does and how it helps. Cut manifestos, filler ("seamless", "elevate", "reimagined"), stacked adjectives before every noun, fourth-wall comments about your own design. Headings lead with benefits, not raw specs ("Lightweight shell", not "2.6 kg Cabin Mass"). Keep headlines whole — no `<br><em>` italic splits. **No em-dashes or spaced en-dashes in generated copy**; always preserve user-supplied text verbatim.

## 6. Pre-delivery checklist (code audit + rendered check)

- [ ] Opening format fits the page type: content/workspace formats have zero marketing hero; hero pages are non-split, bleed to `y = 0`, `<= 25` words of support, one primary action, no bottom KPI strip.
- [ ] Typography: `<= 2` families (`tabular-nums` instead of a 3rd mono font), `<= 3` body size steps below the hero (4 only for a requested dense dashboard/table), consistent body sizing, sentence-case labels, zero `< 13px` above the fold.
- [ ] Zero decorative clutter: sections start with `<h1>`/`<h2>`, zero eyebrow kickers, zero non-interactive chips/badges/tags, zero fake numbering or `LIVE`/`SCROLL` cues, `<= 1` primary CTA per section, non-button controls for choices, zero nested cards.
- [ ] Copy hygiene: benefit-led headings, whole headlines, zero em-dashes in generated copy, explicit transition properties, `prefers-reduced-motion` honored.
- [ ] **Rendered visual check (required)**: serve over HTTP so webfonts/assets load, screenshot desktop opening viewport **and** scrolled below-the-fold **and** `390x844` mobile, then look at the images yourself. Verify single-line desktop nav, clean scrolled-header separation, no text/visual collisions, hierarchy sustained to the footer, no horizontal overflow or clipped display words. Apply all fixes in one focused pass.

Headless rendering on this host: `chromium --dump-dom` for computed values, or `--screenshot` + PIL pixel sampling (see `headless-gui-automation`).

## Project notes (大爆 / gddla-main)

- gddla-main's Quiet Luxury palette (**oat `#fbf9f5` + champagne gold `#b89c72` + Cormorant serif**) is an explicit, user-owned brand decision, not a model reflex. The anti-beige rule does **not** apply to it — do not "fix" the brand palette. The rest applies fully: no eyebrow kickers, no button walls, no nested cards, `<= 3` body sizes, no em-dashes, no fake telemetry.
- Elements sitting on a fixed light surface need fixed hex text colors so dark mode does not flip them to white-on-white.
- Never display GitHub links in gddla.com UI (standing user rule, also in AGENTS.md).
- Tailwind v4 is CSS-first: colors live in `src/styles/global.css` under `@theme` / `@variant dark`; rename nothing in templates, change values only.
