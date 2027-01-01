---
name: "Forma Studio Design System"
description: "A crisp, minimal, precision-crafted creative tool design system for Forma, a modern mobile-first graphic design platform."
---

## Overview

Forma is a precision graphic design studio built for creators, marketers, and brand teams who want speed without visual clutter. The interface steps back so the user's artwork takes center stage: crisp neutral surfaces, subtle hairline borders, and restrained electric-violet accents guide focus to the canvas and primary actions.

The design language blends **Minimalism** and **Corporate / Modern** tool craft—inspired by professional vector and layout studios rather than consumer template feeds. Every panel, toolbar, and bottom sheet uses clean geometry, high-contrast typography, and immediate tactile feedback.

## Colors

The palette pairs high-contrast **Charcoal** (`#171717`) and **Pure White** (`#FFFFFF`) with **Soft Grey** (`#F3F4F6`) workspace surfaces, anchored by **Accent Purple** (`#7357E8`) for primary actions, active selections, and focus rings.

- **Primary & Accent:** `#5A3BCE` serves as the accessible primary action fill with `#FFFFFF` text, while `#7357E8` (`primary-container` / `accent-purple`) drives brand highlights, active tool indicators, and selection outlines.
- **Workspaces & Surfaces:** Clean white cards (`#FFFFFF`) sit against `#F3F4F6` (`surface-container-low`) and `#EAE7E7` (`surface-container-high`) canvas backdrops so artwork boundaries remain unmistakable.
- **Semantic States:** Status colors (`success`, `warning`, `error`) are reserved strictly for autosave indicators, validation, and destructive confirmations.

```yaml
colors:
  accent-purple: "#7357E8"
  charcoal: "#171717"
  soft-grey: "#F3F4F6"
  success: "#15803D"
  warning: "#B45309"
  light:
    primary: "#5A3BCE"
    on-primary: "#FFFFFF"
    primary-container: "#7357E8"
    on-primary-container: "#F9F3FF"
    secondary: "#605692"
    on-secondary: "#FFFFFF"
    secondary-container: "#C7BBFF"
    on-secondary-container: "#524884"
    tertiary: "#864800"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#A95D00"
    on-tertiary-container: "#FFF3ED"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFFFF"
    on-background: "#171717"
    surface: "#FFFFFF"
    surface-dim: "#DCD9D9"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F4F6"
    surface-container: "#EAE7E7"
    surface-container-high: "#E5E2E1"
    surface-container-highest: "#DCD9D9"
    on-surface: "#171717"
    surface-variant: "#E6DFF3"
    on-surface-variant: "#484554"
    outline: "#797586"
    outline-variant: "#D4D4D8"
    inverse-surface: "#171717"
    inverse-on-surface: "#F3F4F6"
    inverse-primary: "#CABEFF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#CABEFF"
    on-primary: "#31009A"
    primary-container: "#7357E8"
    on-primary-container: "#F9F3FF"
    secondary: "#CABEFF"
    on-secondary: "#322761"
    secondary-container: "#483E79"
    on-secondary-container: "#B8ACF0"
    tertiary: "#FFB77A"
    on-tertiary: "#4C2700"
    tertiary-container: "#A95D00"
    on-tertiary-container: "#FFF3ED"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#171717"
    on-background: "#F3F4F6"
    surface: "#171717"
    surface-dim: "#131313"
    surface-bright: "#2A2A2A"
    surface-container-lowest: "#0E0E0E"
    surface-container-low: "#1F1F1F"
    surface-container: "#262626"
    surface-container-high: "#2E2E2E"
    surface-container-highest: "#383838"
    on-surface: "#F3F4F6"
    surface-variant: "#484554"
    on-surface-variant: "#C9C4D7"
    outline: "#938EA0"
    outline-variant: "#3F3F46"
    inverse-surface: "#F3F4F6"
    inverse-on-surface: "#171717"
    inverse-primary: "#6142D5"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Forma pairs **Space Grotesk** for display and section headings with **Geist** for crisp interface controls, toolbars, and body copy, and **Geist Mono** for exact canvas dimensions, zoom percentages, and color values. Numeric readouts use tabular numerals so coordinates and dimensions never jitter while dragging.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Geist"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a persistent `220px` left navigation rail on dashboard views and a compact `48px` top bar + `64px` tool rail in the editor, keeping the main workspace fluid. Mobile layouts (`390px`) replace sidebars with a fixed `64px` bottom navigation bar and expandable bottom sheets so the canvas and primary actions remain thumb-accessible with zero horizontal overflow. All spacing follows a strict `4px` / `8px` grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Forma uses **Low-contrast outlines** and **Tonal layers** rather than heavy drop shadows or glassmorphism. Cards and tool panels sit cleanly on `#FFFFFF` or `#F3F4F6` with `1px` `outline-variant` borders. Only floating menus, popovers, and the active artboard canvas receive minimal, crisp ambient shadows (`0 4px 16px rgba(23, 23, 23, 0.08)`). Backdrop blur and glowing effects are strictly avoided.

## Shapes

Corner radii are moderate and disciplined so UI chrome feels precise and never bubbly. Controls and thumbnails use `8px` (`DEFAULT`), cards and panels use `12px` (`lg`), and modals/bottom sheets use `16px` (`xl`), while pills and avatars use `full`.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 10px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and mechanical. Hover, selection, and toggle states resolve in `100ms`, while drawers, dropdowns, and bottom sheets enter smoothly in `200ms` with a crisp deceleration curve. Nothing loops or animates purely for decoration, and `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Interface copy is **direct, concise, and action-oriented**.
- **Capitalisation:** Sentence case for headings, labels, and menu items; concise verb-noun phrases for primary actions (`Start Design`, `Use Template`, `Export Design`).
- **Terminology:** Always use `Design` (not "Project" or "File") for user creations, `Format` for canvas presets, and `Brand Kit` for brand assets.
- **Formatting:** Dimensions are written in `Geist Mono` (`1080 × 1080 px`), relative timestamps stay short (`Edited 2h ago`, `Edited Dec 28`), and empty/error states always pair a clear explanation with one immediate next action.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
