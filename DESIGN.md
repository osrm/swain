---
name: "SWAIN Curated Editorial"
description: "An understated, curatorial fashion design system for SWAIN, an independent Korean necktie and bow tie rental house."
---

## Overview

SWAIN is an independent curator of neckties and bow ties offered through rental (Hermès, Tom Ford, Zegna, Burberry). Grounded in the **Quiet Editorial** and **Curated Editorial** art direction, the system pairs generous mineral-white and pale-greige whitespace, centered wordmark navigation, hairline rules, and subtle publication plate indexing (`PLATE 01`, `FIG. 01`) with restrained, factual Korean copy.

## Colors

The palette pairs soft mineral white (`#F7F6F3`) with warm pale greige (`#ECEAE5`) and pale slate-mist (`#E6E9EC`), anchored by charcoal ink (`#18191B`) and deep muted slate-navy (`#243447`) accents.

- **Primary (`#243447`):** Deep muted slate-navy used for primary actions, active states, and plate markers.
- **Surface (`#F7F6F3` / `#ECEAE5` / `#E6E9EC`):** Soft mineral white ground (`surface`) paired with warm pale greige (`surface-container-low`) and pale slate-mist (`surface-container`).
- **Outline (`#D8D6D0`):** Crisp `1px` hairline rules for editorial structure without heavy borders or shadows.

```yaml
colors:
  light:
    primary: "#243447"
    on-primary: "#F7F6F3"
    primary-container: "#32465E"
    on-primary-container: "#E6E9EC"
    secondary: "#5A5D63"
    on-secondary: "#F7F6F3"
    secondary-container: "#ECEAE5"
    on-secondary-container: "#18191B"
    tertiary: "#4E2A2E"
    on-tertiary: "#F7F6F3"
    tertiary-container: "#683C40"
    on-tertiary-container: "#F5E6E7"
    error: "#9E2A2B"
    on-error: "#F7F6F3"
    error-container: "#F9E2E2"
    on-error-container: "#6B1617"
    background: "#F7F6F3"
    on-background: "#18191B"
    surface: "#F7F6F3"
    surface-dim: "#E2DFD9"
    surface-bright: "#FAF9F7"
    surface-container-lowest: "#FAF9F7"
    surface-container-low: "#ECEAE5"
    surface-container: "#E6E9EC"
    surface-container-high: "#DFDCD6"
    surface-container-highest: "#D8D6D0"
    on-surface: "#18191B"
    surface-variant: "#ECEAE5"
    on-surface-variant: "#5A5D63"
    outline: "#767980"
    outline-variant: "#D8D6D0"
    inverse-surface: "#18191B"
    inverse-on-surface: "#F7F6F3"
    inverse-primary: "#B8C5D4"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#B8C5D4"
    on-primary: "#18191B"
    primary-container: "#243447"
    on-primary-container: "#E6E9EC"
    secondary: "#B4B7BD"
    on-secondary: "#18191B"
    secondary-container: "#2C2E33"
    on-secondary-container: "#ECEAE5"
    tertiary: "#D9B4B7"
    on-tertiary: "#3A1C1F"
    tertiary-container: "#4E2A2E"
    on-tertiary-container: "#F5E6E7"
    error: "#F2B8B5"
    on-error: "#601410"
    error-container: "#8C1D18"
    on-error-container: "#F9DEDC"
    background: "#161719"
    on-background: "#ECEAE5"
    surface: "#161719"
    surface-dim: "#161719"
    surface-bright: "#2A2C30"
    surface-container-lowest: "#111214"
    surface-container-low: "#1E2023"
    surface-container: "#24272B"
    surface-container-high: "#2E3136"
    surface-container-highest: "#383B41"
    on-surface: "#ECEAE5"
    surface-variant: "#2E3136"
    on-surface-variant: "#B4B7BD"
    outline: "#8C8F96"
    outline-variant: "#383B41"
    inverse-surface: "#ECEAE5"
    inverse-on-surface: "#18191B"
    inverse-primary: "#243447"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Typography pairs **Cormorant Garamond** and **Noto Serif KR** (`display` role) for calm editorial headings with **IBM Plex Sans KR** (`body` role) for Korean UI and factual descriptions, and **IBM Plex Mono** (`label-sm` role) for plate indices, prices, dimensions, and dates.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 42px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.4px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.2px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -0.3px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 25px
    letterSpacing: 0px
  body-md:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  body-sm:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "IBM Plex Sans KR"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.6px
```

## Layout & Spacing

A desktop-first **12-column editorial grid** (max-width `1440px` with `32px` gutters and `56px` outer page margins on desktop; collapsing to `16px` gutters and `24px` margins on mobile).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 56px
```

## Elevation & Depth

SWAIN uses **flat tonal layering and hairline rules** (`1px` `outline-variant`) rather than drop shadows or rounded cards.

## Shapes

Sharp, architectural rectangles (`0px` radius) define all photography frames, product cards, buttons, and form inputs.

```yaml
rounded:
  sm: 0px
  DEFAULT: 0px
  md: 0px
  lg: 0px
  xl: 0px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and restrained (`150ms` ease-out for state changes).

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
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Language:** Primary UI is concise, natural, factual Korean (`한국어`), using `장바구니` for the shopping bag.
- **Tone:** Avoid words such as "럭셔리", "하이엔드", "프리미엄", "품격", and sentimental wedding clichés. Describe weave, blade width, pattern, and pairing factually.
- **Pricing & Dates:** Transparent tier pricing (`1점 ₩50,000`, `2점 ₩90,000`, `3점 ₩135,000`, `4점 ₩180,000`) and booking window (`3개월 전 ~ 1주 전 예약 가능`) in tabular numerals.

## Components

- **Button** → `@components/button.html`
- **Card** → `@components/card.html`
- **Chip** → `@components/chip.html`
- **Date Picker** → `@components/date-picker.html`
- **Typography** → `@components/typography.html`

## Do's and Don'ts

- **Do:** Use sharp `0px` corners, centered `SWAIN` wordmark header, generous whitespace, and `1px` `outline-variant` hairline rules.
- **Do:** Keep product photography on warm taupe studio backgrounds or clean editorial paper surfaces.
- **Don't:** Use heavy dark bands, bulky dashboard filters, rounded cards, drop shadows, or promotional slogans.

---

Implementation note: Component HTML files referenced above have not been supplied. This document preserves the provided design-system specification; it is not a confirmation that all mockup business policies have been finalized.

## Wordmark (provisional reference)

Use the shared `assets/wordmark.css` for all live header/footer SWAIN wordmarks. The reference is the original ChatGPT three-image homepage mockup, which rendered literal spaced uppercase text using the chat UI's default medium-weight typography, not the Stitch logo. Use native UI sans-serif, 500, 16px / 24px, tracking 0.30em as a visual approximation. The exact chat UI font is not confirmed and the native font can vary by operating system. Keep the editorial heading typography unchanged.
