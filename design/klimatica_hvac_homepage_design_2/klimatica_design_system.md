---
name: "Klimatica — Artigianato Caldo"
description: "Warm, trustworthy local Italian heating and air conditioning design system for Klimatica (Mantova e Verona), pairing Fraunces serif headings with DM Sans body copy on warm cream and sand surfaces."
---

## Overview

Klimatica is a family-run heating and air conditioning company serving homes and small businesses across Mantova and Verona. The design system embodies **warm local craftsmanship**: organic rounded shapes, generous breathing room, soft beige and cream surfaces, deep trustworthy teal for structure and headings, and inviting terracotta orange for primary actions. Every interaction feels personal, transparent, and approachable—never cold or corporate.

## Colors

The palette preserves Klimatica's exact brand colors while pairing each surface with high-contrast text tones from the generated tonal spreads.

- **Warm Cream (`warm-cream`):** Primary page canvas (`#FAF6F0`), evoking sunlit Italian plaster walls.
- **Sand (`sand`):** Elevated card surface (`#EADBC8`) for product offers, team highlights, and featured containers.
- **Deep Teal (`deep-teal`):** Primary structural brand color (`#1F4E5F`) used for headings, navigation anchors, and the footer.
- **Terracotta Orange (`terracotta-orange`):** Primary call-to-action fill (`#E2683C`), paired with deep espresso text (`on-terracotta: "#390C00"`) for crisp readability and warmth.
- **Charcoal Text (`charcoal-text`):** Primary body copy (`#2B2B2B`) with muted secondary ink (`text-muted: "#5F5E5E"`).

```yaml
colors:
  warm-cream: "#FAF6F0"
  on-warm-cream: "#2B2B2B"
  sand: "#EADBC8"
  on-sand: "#2B2B2B"
  sand-soft: "#FEEEDB"
  sand-border: "#D3C4B2"
  surface-warm-white: "#FEFCF9"
  surface-cream-soft: "#F4F0EA"
  deep-teal: "#1F4E5F"
  on-deep-teal: "#FFFFFF"
  teal-dark: "#003545"
  on-teal-dark: "#FFFFFF"
  teal-soft: "#DFF4FF"
  on-teal-soft: "#001F29"
  teal-mid: "#376476"
  terracotta-orange: "#E2683C"
  on-terracotta: "#390C00"
  terracotta-soft: "#FFEDE8"
  on-terracotta-soft: "#5C1900"
  terracotta-dark: "#832700"
  charcoal-text: "#2B2B2B"
  text-muted: "#5F5E5E"
  whatsapp-green: "#1E7E45"
  on-whatsapp: "#FFFFFF"
  star-amber: "#B45309"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  status-ok: "#16A34A"
  status-ok-bg: "#DCFCE7"
  status-ok-text: "#15803D"
  status-warn: "#F59E0B"
  status-warn-bg: "#FEF3C7"
  status-warn-text: "#92400E"
  status-err: "#DC2626"
  status-err-bg: "#FEE2E2"
  status-err-text: "#B91C1C"
  status-info: "#2563EB"
  status-info-bg: "#DBEAFE"
  status-info-text: "#1D4ED8"
  admin-bg: "#F8FAFC"
  admin-surface: "#FFFFFF"
  admin-border: "#E2E8F0"
  admin-muted: "#64748B"
  dark-bg: "#0F172A"
  dark-surface: "#1E293B"
  dark-border: "#334155"
  dark-text: "#F8FAFC"
  dark-muted: "#94A3B8"
  dark-ok-bg: "#052E16"
  dark-ok-text: "#86EFAC"
  dark-info-bg: "#172554"
  dark-info-text: "#93C5FD"
  dark-warn-bg: "#451A03"
  dark-warn-text: "#FCD34D"
  dark-err-bg: "#450A0A"
  dark-err-text: "#FCA5A5"
```

## Typography

Headings use **Fraunces**, a friendly, expressive soft-serif that feels human and rooted in craft. All body copy, navigation, specs, and form controls use **DM Sans** with generous line heights (`1.6`–`1.65`) for effortless scanning.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.1px
  headline-sm:
    fontFamily: "Fraunces"
    fontSize: 21px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "DM Sans"
    fontSize: 19px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "DM Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "DM Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
```

## Layout & Spacing

Desktop layouts use a centered **Fixed-Max-Width Grid** (`max-w-[1240px]` inside a `1440px` canvas) with generous vertical section rhythm (`64px`–`80px` between sections). Mobile (`390px`) collapses multi-column grids to single-column stacks or horizontal swipe carousels (for the team portraits) with `20px` side margins and bottom clearance for the sticky terracotta action bar.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved primarily through **tonal layering** (`warm-cream` → `surface-warm-white` / `sand`) and soft, warm-tinted ambient shadows (`0 10px 30px -10px rgba(31, 78, 95, 0.08)`), paired with subtle `sand-border` (`#D3C4B2`) outlines where interactive cards or inputs meet light backgrounds.

## Shapes

Organic, welcoming rounded corners define the brand—generous pill buttons (`full`), soft card corners (`xl` / `2xl`), and circular portraits for the local team.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  2xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are gentle and reassuring, never flashy. Interactive buttons and cards respond with subtle color and `translateY(-2px)` lift over `200ms ease-out`. Accordions and seasonal switches transition smoothly while respecting `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, neighbourly, clear, and honest ("Siamo di qui, conosciamo le vostre case."). Avoid corporate buzzwords or cold technical jargon.
- **Language:** Natural, idiomatic Italian throughout (`Preventivo gratuito`, `Sopralluogo gratuito`, `IVA e installazione incluse`).
- **Capitalisation:** Sentence case for headings, buttons, and labels.
- **Numbers & currency:** Italian formatting with comma decimals and euro symbol (`1.490 €`, `4,7 ★`, `389 182 2807`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
