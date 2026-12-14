---
name: "RobleLabs Enterprise Design System"
description: "B2B FinTech/RegTech design system for RobleLabs (roblelabs.cl), combining RobleLabs' biometric identity palette and DM Sans typography with Sovos-inspired architectural layouts, surface polarity, and motion."
---

## Overview

RobleLabs is an enterprise B2B biometric identity verification, SmartPOS, and advanced digital signature platform operating across Latin America (`roblelabs.cl`). The design system conveys institutional trust, regulatory rigor, and operational speed for banking, telecom, retail, and public-sector decision-makers.

Drawing from a **Corporate / Modern** aesthetic adapted to the **Sovos** enterprise architecture, the interface pairs a crisp, high-contrast light canvas (`#FFFFFF` and `#F8FAFC`) with authoritative Deep Charcoal (`#1E2229`) platform and bento metric bands. Brand energy is anchored by RobleLabs Primary Red (`#E62337`) and Dark Corporate Umber (`#674230`), with DM Sans delivering geometric clarity across Spanish-first enterprise interfaces.

## Colors

The palette preserves RobleLabs' core brand colors (`#E62337`, `#674230`, `#1E2229`, `#4A5568`, `#F1F5F9`, `#FFFFFF`) and semantic statuses (`#10B981`, `#F59E0B`, `#2563EB`), while adopting Sovos's alternating light/dark surface polarity:

- **Primary Red (`#E62337`)**: Focal brand accent, outline borders, active indicators, and high-impact graphic rings. For WCAG AA white-text button fills (`on-primary: #FFFFFF`), use `primary` (`#BF0024`) from the primary tonal spread.
- **Dark Corporate (`#674230`)**: Secondary brand umber for editorial H2 headings, secondary icon containers, and warm depth accents.
- **Deep Charcoal (`#1E2229`)**: Primary body/heading ink on light surfaces, utility top-bar background, and dark Bento / Platform Suite sections.
- **Light & Dark Polarity**: Light mode anchors hero sections, suite cards, and ROI case study strips (`#FEF2F2` / `#ECFDF5` / `#FFEDE6` tints). Dark mode (`#1E2229` / `#272C35`) anchors the utility bar, platform overview bands, metric bento grids, and footer.

```yaml
colors:
  primary-red: "#E62337"
  primary-red-hover: "#C81D2F"
  dark-corporate: "#674230"
  deep-charcoal: "#1E2229"
  slate-gray: "#4A5568"
  soft-neutral: "#F1F5F9"
  canvas-light: "#F8FAFC"
  pure-white: "#FFFFFF"
  border-subtle: "#E2E8F0"
  success-green: "#10B981"
  warning-amber: "#F59E0B"
  blue-accent: "#2563EB"
  primary-95: "#FFEDEB"
  secondary-95: "#FFEDE6"
  success-95: "#BEFFDB"
  info-95: "#EEF0FF"
  light:
    primary: "#BF0024"
    on-primary: "#FFFFFF"
    primary-container: "#FFDAD8"
    on-primary-container: "#410006"
    secondary: "#674230"
    on-secondary: "#FFFFFF"
    surface: "#FFFFFF"
    surface-alt: "#F8FAFC"
    surface-container: "#F1F5F9"
    on-surface: "#1E2229"
    on-surface-muted: "#4A5568"
    outline: "#E2E8F0"
  dark:
    primary: "#FF5357"
    on-primary: "#410006"
    surface: "#1E2229"
    surface-container: "#272C35"
    on-surface: "#FFFFFF"
    on-surface-muted: "#CBD5E1"
    outline: "#334155"
```

## Typography

**DM Sans** is the sole UI and display typeface, chosen for its geometric precision, clean tabular legibility, and strong Spanish diacritic support. **JetBrains Mono** is reserved for hex codes, RUT/ID inputs, API keys, and technical telemetry.

- **Display / H1 (`44px`, Bold `700`)**: Hero headlines on desktop, scaling down to `32px` on mobile (`display-lg-mobile`).
- **Section H2 (`32px`, Bold `700`)**: Major section headers, frequently paired with Dark Corporate (`#674230`) on light bands or Pure White (`#FFFFFF`) on dark bands.
- **Subsection H3 (`22px`, SemiBold `600`)**: Product titles (`SmartPOS Biométrico`) and Suite card headers.
- **Body (`16px`, Regular `400`)**: Enterprise copy at `1.6` line-height for effortless scanning.
- **Label / Tag (`12px`, Medium `500`, uppercase)**: Category tags (`PRESENCIAL / PUNTO DE VENTA`) with `0.08em` tracking.
- **Button / CTA (`14px`, Bold `700`)**: Action labels (`Agenda una Demo`, `Agenda una llamada`).

```yaml
typography:
  display-lg:
    fontFamily: "DM Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -1.1px
  display-lg-mobile:
    fontFamily: "DM Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-md:
    fontFamily: "DM Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  title-lg:
    fontFamily: "DM Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-cta:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.14px
  label-tag:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.96px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width Grid** (`1360px` max container, `12` columns, `24px` gutters, `48px` horizontal page padding) following Sovos's alternating section cadence:

1. **Two-Tier Enterprise Header**: Compact `#1E2229` utility bar (`Documentación API`, `Soporte`, `Trust Center`, `Iniciar Sesión`, `Latinoamérica (ES)`) above the main `#FFFFFF` navigation bar.
2. **Hero Claro + Collage Orbital**: Split 2-column hero with bold H1, dual CTAs, and concentric orbital rings framing floating KPI badges.
3. **Barra de Confianza**: Full-width accent strip showcasing enterprise client logos.
4. **Plataforma Unificada (Banda Oscura `#1E2229`)**: Overview header paired with two split white **Suite Cards** containing hairline-separated product links (`→`).
5. **Casos de Éxito (Tiras ROI)**: Quote + tinted metric strip (`70% Reducción en tasa de fraude`).
6. **Bento Oscuro de Métricas**: Asymmetric `#1E2229` / `#272C35` grid highlighting `400K+` SmartPOS, `99.8%` NIST accuracy, and `5 seg` NFC read time.

On tablet (`768px`) and mobile (`390px`), multi-column grids collapse cleanly to `2` columns and `1` column respectively with `16px`–`20px` outer padding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 48px
```

## Elevation & Depth

Hierarchy relies on **structural hairline borders (`1px solid #E2E8F0`)** and **surface polarity shifts** (`#FFFFFF` vs `#F8FAFC` vs `#1E2229`) rather than heavy drop shadows.

- **Cards & Panels**: Flat `#FFFFFF` surfaces with `1px solid #E2E8F0` borders; Suite cards and hover states add a subtle diffused shadow (`0 6px 20px rgba(30, 34, 41, 0.05)`).
- **Dark Bento Tiles**: `#272C35` containers on `#1E2229` background with `1px solid rgba(255, 255, 255, 0.10)` borders that transition to `rgba(230, 35, 55, 0.65)` on hover.
- **Floating Hero KPIs & HUD Badges**: Crisp backdrop-filtered overlays (`rgba(30, 34, 41, 0.90)`) over device photography for immediate legibility.

## Shapes

Adapted to Sovos's sharp architectural precision, interactive controls use tight corner radii while structural cards maintain approachable enterprise geometry.

- **Buttons, Inputs & Tags (`4px`)**: Crisp architectural corners (`rounded-sm`) for all CTAs, form fields, utility pills, and HUD badges.
- **Icon Containers & Dropdowns (`8px`)**: Subtle rounding (`rounded`) for 24px stroke icon boxes and navigation dropdowns.
- **Suite Cards, Bento Tiles & Board Shells (`12px`)**: Clean `12px` radius (`rounded-md`) for product suites, service cards, and dark bento metric blocks.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion reinforces precision and live biometric responsiveness without distracting from enterprise workflows. All transitions use `transform` and `opacity` only, respecting `prefers-reduced-motion`.

- **Interactive Feedback (`200ms`, `cubic-bezier(0.22, 1, 0.36, 1)`)**: Buttons lift `-1px` on hover; Suite link arrows (`→`) slide `+4px` horizontally; Dark Bento borders illuminate smoothly.
- **Surface Enter (`300ms`, `cubic-bezier(0.22, 1, 0.36, 1)`)**: Accordions, dropdowns, and scroll-revealed bands decelerate cleanly into place.
- **Orbital & Biometric Ambient Loops**: Concentric hero/HUD rings rotate continuously (`28000ms linear`) while floating KPI chips oscillate gently (`4500ms ease-in-out`).

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  orbit-loop:
    duration: 28000ms
    delay: 0ms
    timingFunction: linear
  kpi-float:
    duration: 4500ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of Voice**: Authoritative, direct, and outcome-driven in **Latin American Spanish (ES-LATAM)**. Focus on measurable fraud reduction, regulatory compliance (Ley 19.799, NIST, KYC), and speed (`en 5 segundos`), avoiding vague marketing hype.
- **Capitalisation**: Sentence case for body copy, navigation items, and accordion questions; Title Case for product names (`SmartPOS Biométrico`, `Match on Card`); Uppercase `12px` for category tags (`PRESENCIAL / PUNTO DE VENTA`).
- **Terminology**: Consistently use *Validación biométrica*, *Prueba de vida*, *Lectura NFC*, *Match on Card 1:1*, and *Firma Electrónica Avanzada (FEA)*.
- **Action Labels**: Specific verb + outcome (`Agenda una Demo`, `Agenda una llamada`, `Hablar por WhatsApp`, `Ver detalles de SmartPOS →`).
- **Numbers & Identifiers**: Use thousands-separator dots and decimal commas for Spanish metrics (`400.000+`, `99,8%`) or compact KPI shorthand (`400K+`, `99.8%`, `5 seg`), and monospace formatting for Chilean RUT/ID inputs (`18.452.910-4`).
