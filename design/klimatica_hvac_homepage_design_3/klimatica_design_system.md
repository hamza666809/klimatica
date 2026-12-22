---
name: "Klimatica Dual Climate Design System"
description: "High-contrast, conversion-focused design system for Klimatica, an Italian HVAC brand balancing cool blue (#2E8BFF) and warm orange (#FF7A1A) on deep navy (#0A1628) and crisp light surfaces."
---

## Overview

Klimatica's design system embodies the **"Dual Climate"** concept: year-round comfort from winter heating to summer cooling. The visual language pairs a deep, authoritative **Navy (`#0A1628`)** hero and footer with crisp **White (`#FFFFFF`)** and **Light Gray (`#F3F5F8`)** conversion sections. Vivid **Cool Blue (`#2E8BFF`)** and **Warm Orange (`#FF7A1A`)** anchor the dual-climate gradient, interactive toggles, and product highlights, while **Red (`#E11D48`)** is strictly reserved for the urgent **"Pronto Intervento"** emergency action.

The target audience is homeowners and businesses in Mantova, Verona, and northern Italy seeking transparent pricing (VAT and installation included), 50% tax deduction clarity, and fast local assistance.

## Colors

Brand colors are preserved verbatim (`navy`, `cool-blue`, `warm-orange`, `white`, `light-gray`, `pronto-red`), paired with contrast-compliant surface, text, and status tokens derived from the Klimatica tonal spread.

```yaml
colors:
  navy: "#0A1628"
  on-navy: "#FFFFFF"
  navy-elevated: "#101C2E"
  navy-surface: "#16243A"
  navy-border: "#253144"
  cool-blue: "#2E8BFF"
  cool-blue-tint: "#ECF0FF"
  cool-blue-deep: "#005DB7"
  on-cool-blue-deep: "#FFFFFF"
  warm-orange: "#FF7A1A"
  warm-orange-tint: "#FFEDE5"
  warm-orange-deep: "#9C4500"
  on-warm-orange-deep: "#FFFFFF"
  pronto-red: "#E11D48"
  on-pronto-red: "#FFFFFF"
  white: "#FFFFFF"
  light-gray: "#F3F5F8"
  surface: "#FFFFFF"
  on-surface: "#0A1628"
  surface-container: "#F3F5F8"
  on-surface-container: "#0A1628"
  surface-container-high: "#E6EBF2"
  on-surface-variant: "#3C475B"
  outline: "#6C778E"
  outline-variant: "#DDE2F2"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning-container: "#FFEDE5"
  on-warning-container: "#773300"
  neutral-container: "#ECF0FF"
  on-neutral-container: "#3C475B"
  status-ok: "#16A34A"
  status-ok-bg: "#DCFCE7"
  on-status-ok-bg: "#14532D"
  status-low: "#F59E0B"
  status-low-bg: "#FEF3C7"
  on-status-low-bg: "#78350F"
  status-out: "#DC2626"
  on-status-out: "#FFFFFF"
  status-out-bg: "#FEE2E2"
  on-status-out-bg: "#7F1D1D"
```

## Typography

**Plus Jakarta Sans** drives all extra-bold headlines, hero statements, and tabular-numeral pricing for maximum commercial clarity, paired with **Instrument Sans** for clean body copy and technical specs, and **Spline Sans Mono** for fiscal codes, BTU readouts, and countdown timers.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 58px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: -0.7px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 26px
    fontWeight: 800
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 800
    lineHeight: 30px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop (1440px) uses a centered `max-w-[1280px]` container with generous `80px` horizontal outer margins, 12-column CSS Grid (`gap-6`), and a dedicated 280px left filter sidebar in the product catalog. Mobile (390px) collapses grids to single-column or horizontal scroll chips, keeps `16px` horizontal padding, and reserves `84px` bottom padding for the sticky 3-action bottom bar and floating SOS button.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 72px
  page-margin: 24px
```

## Elevation & Depth

Depth is conveyed through crisp surface contrast between `#0A1628` navy bands, `#FFFFFF` cards, and `#F3F5F8` section grounds, reinforced by `1px` `outline-variant` borders and soft tinted ambient shadows on interactive cards and floating 3D HVAC renders.

## Shapes

Modern, energetic geometry with pill-shaped primary CTAs, toggles, and stock badges (`full`), `16px` (`lg`) cards, and `12px` (`md`) inputs and spec pills.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, purposeful transitions (`150ms` `ease-out`) on the Freddo/Caldo hero climate toggle, filter chips, FAQ accordions, and interactive calculators. Only `transform`, `opacity`, and color properties animate.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

All on-page copy is in natural, trustworthy Italian. Tone is direct, transparent, and conversion-oriented—highlighting all-inclusive pricing ("IVA e installazione incluse"), 50% tax deduction, zero-interest financing ("TAN 0% TAEG 0%"), and local presence in Mantova, Verona, and northern Italy. Prices use Italian euro formatting with `tabular-nums` (`€ 1.290`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
