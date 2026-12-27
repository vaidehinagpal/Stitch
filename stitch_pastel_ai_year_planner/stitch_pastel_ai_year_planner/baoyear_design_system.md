---
name: "BaoYear — Pastel Editorial Planner"
description: "A pastel, cute, editorial New Year planner design system for women in their 20s and 30s, guided by Bao the Panda."
---

## Overview

BaoYear blends the calm, structured clarity of an editorial paper planner with soft pastel warmth and playful companionship. Designed for women in their 20s and 30s planning their year across career, wellness, finances, and creative life, the interface pairs crisp white and blush-cream surfaces with sakura pink and matcha sage accents. A floating, context-aware panda guide named Bao accompanies every screen with gentle encouragement and AI pathway suggestions.

## Colors

The palette is anchored in soft blush-cream surfaces (`#FFF8F8` and `#FFF0F2`) inspired by aesthetic paper planners and matcha-and-pastry flatlays. Deep rose-berry (`#9A3A5A`) and matcha sage (`#48654F`) provide accessible contrast for primary actions and badges, while pastel washes (`sakura-wash`, `matcha-wash`, `butter-wash`, `lavender-wash`) color-code goal categories and section headers without visual noise.

- **Primary:** Deep rose-berry for primary CTAs, active states, and Pro accents.
- **Secondary:** Matcha sage for wellness, synced calendar states, and positive AI pathway chips.
- **Pastel Washes:** Soft tints used for category pills, planner header bars, and moodboard frames.

```yaml
colors:
  sakura-wash: "#FFECEF"
  sakura-ink: "#610B2E"
  matcha-wash: "#D8F9DD"
  matcha-ink: "#1A3623"
  butter-wash: "#FFF6D6"
  butter-ink: "#4A3800"
  lavender-wash: "#F2EBFF"
  lavender-ink: "#371E66"
  light:
    primary: "#9A3A5A"
    on-primary: "#FFFFFF"
    primary-container: "#B95272"
    on-primary-container: "#FFFBFF"
    secondary: "#48654F"
    on-secondary: "#FFFFFF"
    secondary-container: "#C7E8CC"
    on-secondary-container: "#1A3623"
    tertiary: "#106A27"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#31843E"
    on-tertiary-container: "#F7FFF2"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F8"
    on-background: "#22191B"
    surface: "#FFF8F8"
    surface-dim: "#E7D6D8"
    surface-bright: "#FFF8F8"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0F2"
    surface-container: "#FCEAEC"
    surface-container-high: "#F6E4E6"
    surface-container-highest: "#F0DEE1"
    on-surface: "#22191B"
    surface-variant: "#F7DCE1"
    on-surface-variant: "#544246"
    outline: "#877276"
    outline-variant: "#DAC0C5"
    inverse-surface: "#382E30"
    inverse-on-surface: "#FFECEF"
    inverse-primary: "#FFB1C4"
  dark:
    primary: "#FFB1C4"
    on-primary: "#610B2E"
    primary-container: "#DB6E8E"
    on-primary-container: "#2F0012"
    secondary: "#AECFB4"
    on-secondary: "#1A3623"
    secondary-container: "#304D39"
    on-secondary-container: "#9DBDA3"
    tertiary: "#84DA88"
    on-tertiary: "#00390F"
    tertiary-container: "#4FA257"
    on-tertiary-container: "#001804"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1A1113"
    on-background: "#F0DEE1"
    surface: "#1A1113"
    surface-dim: "#1A1113"
    surface-bright: "#413639"
    surface-container-lowest: "#140C0E"
    surface-container-low: "#22191B"
    surface-container: "#271D1F"
    surface-container-high: "#312729"
    surface-container-highest: "#3D3234"
    on-surface: "#F0DEE1"
    surface-variant: "#544246"
    on-surface-variant: "#DAC0C5"
    outline: "#A28B8F"
    outline-variant: "#544246"
    inverse-surface: "#F0DEE1"
    inverse-on-surface: "#382E30"
    inverse-primary: "#9D3C5C"
```

## Typography

**Playfair Display** brings an editorial, journal-like elegance to page titles, moodboard quotes, and section headers. **Alata** provides friendly, geometric clarity for goal trees, form prompts, and navigation. **Red Hat Mono** handles timestamps, flip-clock digits, and tabular progress percentages.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Playfair Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Alata"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Alata"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.15px
  body-md:
    fontFamily: "Alata"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Alata"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Alata"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens use a centered 1280px max-width container with generous 24px–32px page margins and a 4px base spacing grid. Multi-column planner boards (such as Goal Pathways and Prompt + Moodboard) use CSS Grid with `gap-6` (24px) between major panels and `gap-3` (12px) within cards.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal layering (`surface` -> `surface-container-low` -> `surface-container-lowest`) paired with delicate `1px` `outline-variant` borders. Floating elements—such as the Bao Panda AI assistant dock and dropdowns—use soft, warm rose-tinted ambient elevation without heavy black drop shadows.

## Shapes

Cards, planner blocks, and moodboard tiles use soft, approachable corners (`16px`–`24px`) while pills, category chips, and primary buttons use full pill radii (`9999px`) for a cute, tactile stationery feel.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion feels gentle and buoyant, like turning a heavy paper page or a soft sticker landing on a spread. Bao the Panda uses a subtle, non-distracting float (`transform: translateY`) on hover or when presenting a new AI suggestion, respecting `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  panda-float:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, encouraging, best-friend-who-has-her-life-together. Never preachy, corporate, or robotic.
- **Capitalisation:** Sentence case for all buttons, navigation items, and goal titles; Title Case reserved for major page headings and brand/tier names ("BaoYear Pro").
- **Action labels:** Concrete verb phrases ("Generate my 2027 moodboard", "Break into sub-goals", "Sync Google Calendar").
- **Numbers & Dates:** Tabular numerals for percentages, countdowns, and time-blocks (`9:00 AM`, `74%`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
