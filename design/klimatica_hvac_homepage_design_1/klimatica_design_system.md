---
name: "Klimatica Design System"
description: "Clean, Apple- and Daikin-inspired Italian HVAC design system built on crisp white surfaces, deep blue authority, ice blue section contrast, and cyan precision accents."
---

## Overview

Klimatica is an Italian HVAC specialist (climatizzatori e caldaie: vendita, installazione e assistenza) operating across Mantova, Verona, and northern Italy. The interface embodies **clean premium tech**—combining Apple's generous whitespace, crisp typographic hierarchy, and subtle glassmorphism with Daikin's engineering clarity and trustworthiness.

The target audience is Italian homeowners and small businesses comparing split air conditioners, multi-split systems, and condensing boilers while evaluating transparent all-inclusive pricing ("IVA e installazione incluse"), 50% tax deductions, and fast local installation. Every surface feels calm, breathable, transparent, and technically authoritative.

## Colors

The palette anchors on pure white (`#FFFFFF`) for maximum product clarity, **Deep Blue** (`#0B3D91`) for primary actions and trust-anchoring bands, **Ice Blue** (`#E8F2FF`) for alternating section backgrounds, **Cyan Accent** (`#00B4D8`) for technical highlights, and **Slate Ink** (`#0F172A`) for crisp legibility. **Success Green** (`#16A34A`) is reserved strictly for availability status ("Disponibile") and verified checkmarks.

```yaml
colors:
  primary: "#0B3D91"
  on-primary: "#FFFFFF"
  primary-hover: "#002C71"
  primary-container: "#E8F2FF"
  on-primary-container: "#0B3D91"
  ice-blue: "#E8F2FF"
  on-ice-blue: "#0F172A"
  cyan-accent: "#00B4D8"
  on-cyan-accent: "#001F27"
  cyan-tint: "#DBF5FF"
  surface: "#FFFFFF"
  surface-subtle: "#F8FAFC"
  surface-card: "#FFFFFF"
  on-surface: "#0F172A"
  on-surface-muted: "#3F465C"
  on-surface-subtle: "#565E74"
  outline: "#CBD5E1"
  outline-subtle: "#E2E8F0"
  success: "#16A34A"
  on-success: "#002109"
  success-tint: "#E8F8EE"
  on-success-tint: "#005320"
  warning: "#F59E0B"
  on-warning: "#291800"
  warning-tint: "#FEF3C7"
  on-warning-tint: "#92400E"
  danger: "#DC2626"
  on-danger: "#FFFFFF"
  danger-tint: "#FEE2E2"
  on-danger-tint: "#991B1B"
  star-gold: "#F59E0B"
  dark-surface: "#0F172A"
  dark-surface-card: "#1E293B"
  dark-surface-subtle: "#283548"
  dark-on-surface: "#F8FAFC"
  dark-on-surface-muted: "#CBD5E1"
  dark-outline: "#334155"
  dark-primary: "#60A5FA"
  dark-on-primary: "#001947"
```

## Typography

A dual-sans system pairs **Manrope** for geometric, confident display and section headings (56px on desktop, 32px on mobile) with **Inter** for highly legible 16px–18px body copy, technical BTU/dB specifications, and transparent pricing tables. All pricing and technical metrics use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 56px
    fontWeight: 800
    lineHeight: 62px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.8px
  headline-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-sm:
    fontFamily: "Manrope"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 25px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop layouts use a centered 1280px max-width container inside a 1440px viewport with generous horizontal margins and vertical section rhythm (64px–88px between sections). Mobile layouts (390px) collapse multi-column grids to single columns or horizontal scroll-snap carousels with 16px–20px horizontal padding and a fixed bottom action bar with matching bottom clearance.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on generous whitespace, alternating `#FFFFFF` and `#E8F2FF` section bands, subtle 1px `#E2E8F0` hairline borders, and soft ambient shadows (`0 8px 30px rgba(15, 23, 42, 0.06)`). The sticky header uses subtle glassmorphism (`bg-surface/85 backdrop-blur-md`) over a crisp bottom hairline.

## Shapes

Cards, promo containers, and interactive panels use **16px** rounded corners (`rounded-lg`) for a friendly, modern hardware feel. Buttons and filter chips use pill or 12px rounded geometry; technical spec pills use soft 8px or pill radii.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel crisp and responsive without theatrical bounce. Hover states and filter switches resolve in 150ms; mobile menu drawers and FAQ accordions animate smoothly in 240ms.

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

- **Language:** 100% natural, contemporary Italian ("Climatizzatori e caldaie a Mantova e Verona", "IVA e installazione incluse", "Disponibile").
- **Tone:** Direct, transparent, reassuring, and technically competent. Avoids hype; leads with concrete numbers (BTU, dB, classe energetica A++, detrazione 50%, € 649).
- **Formatting:** European/Italian currency and decimal conventions (`4,7 ★`, `€ 649`, `9.000 BTU`, `da € 27/mese – TAEG 0%`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Slider** → `@components/slider.html` — `slider-continuous`, `slider-discrete`, `slider-range`
