---
name: "Hotel Royal Pedregal — Pedregal Volcanic Modernism"
description: "Editorial luxury hospitality design system inspired by Southern Mexico City modernist architecture: warm travertine limestone, dark volcanic basalt, botanical moss, and terracotta."
---

## Overview

**Pedregal Volcanic Modernism** is an editorial, architectural design system created for **Hotel Royal Pedregal** in Southern Mexico City. Drawing directly from the modernist heritage of Jardines del Pedregal—where volcanic basalt stone meets warm travertine, raw architectural concrete, and lush botanical gardens—the system prioritizes tactile flat surfaces, crisp 1px hairline structure, generous editorial breathing room, and high-contrast photography.

The aesthetic rejects generic SaaS gradients, neon accents, cluttered popups, glassmorphism blurs, and heavy drop shadows. Hierarchy is established through typographic scale (pairing expressive serif headlines with crisp geometric sans-serif body copy and uppercase monospace architectural metadata) and disciplined tonal contrast between Travertine Limestone (`#F6F3EC`), Warm Sand (`#EDE8DD`), and Volcanic Basalt (`#161615`).

## Colors

The palette preserves the exact architectural material tones of Southern Mexico City:

- **Travertine Limestone & Warm Sand:** Primary light canvas (`#F6F3EC`) and secondary elevated surface (`#EDE8DD`), paired with deep basalt ink (`#181715`) and warm stone body copy (`#57534A`).
- **Volcanic Basalt:** Deep editorial contrast sections (`#161615`) with warm travertine text (`#F6F3EC`) and subtle dark hairline dividers (`#2E2D2A`).
- **Pedregal Terracotta & Botanical Moss:** Primary action accent (`#B55434`, hover `#9D4224`) paired with crisp white text (`#FFFFFF`), and secondary botanical accent (`#24382E`).
- **Hairline Dividers:** Crisp 1px architectural borders (`#DCD6C8`) that structure grids without drop shadows.

```yaml
colors:
  travertine-limestone: "#F6F3EC"
  warm-sand: "#EDE8DD"
  volcanic-basalt: "#161615"
  basalt-surface: "#1E1D1B"
  basalt-border: "#2E2D2A"
  primary-ink: "#181715"
  secondary-ink: "#57534A"
  pedregal-terracotta: "#B55434"
  pedregal-terracotta-hover: "#9D4224"
  on-terracotta: "#FFFFFF"
  botanical-moss: "#24382E"
  on-moss: "#F6F3EC"
  hairline: "#DCD6C8"
  dark-muted: "#B8B2A6"
  surface-white: "#FFFFFF"
```

## Typography

Three Google Fonts establish clear architectural hierarchy:

- **Cormorant Garamond** (300 Light & 400 Regular, tight `-0.02em` tracking) for hero statements, section titles, and metric figures.
- **Plus Jakarta Sans** (400 Regular, 500 Medium, 600 SemiBold) for navigation, body copy, and interactive controls.
- **JetBrains Mono** (400 Regular, 500 Medium, uppercase, `0.08em` tracking) for geographic coordinates, room dimensions (`m²`), architectural tags, and micro-benefits.

```yaml
typography:
  display-xl:
    fontFamily: "Cormorant Garamond"
    fontSize: 60px
    fontWeight: 300
    lineHeight: 64px
    letterSpacing: -1.2px
  display-xl-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 38px
    letterSpacing: -0.6px
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 54px
    letterSpacing: -0.96px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 38px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.76px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.4px
  title-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 30px
    letterSpacing: -0.2px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.88px
  mono-xs:
    fontFamily: "JetBrains Mono"
    fontSize: 10px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.8px
```

## Layout & Spacing

Designed for a **1440px editorial desktop canvas** with generous vertical rhythm (`96px`–`120px` section padding) and a 12-column architectural grid with `64px` outer horizontal margins (`1312px` content width). Borders collapse cleanly into shared 1px hairline grids without double-thick seams.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-md: 80px
  section-lg: 112px
  page-margin: 64px
```

## Elevation & Depth

All surfaces are **strictly flat and tactile**—zero drop shadows, zero ambient glows, and zero backdrop blurs. Depth is communicated exclusively through tonal surface shifts (`#F6F3EC` → `#EDE8DD` → `#161615`) and crisp 1px architectural hairline dividers (`#DCD6C8` on light surfaces, `#2E2D2A` on dark basalt).

## Shapes

Architectural precision dictates **sharp 2px corners** (`2px`) across cards, buttons, inputs, and filter frames, with `0px` (`none`) on full-bleed sections and structural grid cells. Pill shapes (`9999px`) are never used.

```yaml
rounded:
  none: 0px
  DEFAULT: 2px
  sm: 2px
  md: 2px
```

## Motion & Micro-interaction

Transitions are crisp, architectural, and restrained—affecting only color, border-color, and opacity over `150ms`–`220ms` (`ease-out`). Layout-shifting animations and decorative loops are prohibited.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Language & Tone:** Spanish (`es-MX`), refined, architectural, and hospitable. Direct, concrete facts (317 habitaciones, 38 m²–110 m², 18 salones, Tezka, Primavera) replace generic luxury clichés.
- **Capitalisation:** Sentence case for headlines and body copy; uppercase with `0.08em` tracking for `JetBrains Mono` coordinates, room specifications, and architectural labels.
- **Numbers & Currency:** Tabular figures (`tabular-nums`), Mexican Pesos (`$1,650 MXN`), and metric dimensions (`38 M²`, `80 M²`, `110 M²`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
