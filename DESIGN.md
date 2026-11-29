---
name: user-design-system
description: >-
  The user's global personal design system ("Material 3 Serene Blue"), combining
  Google Material Design 3 Baseline architecture with the Serene Blue palette,
  curated semantic accents, and high-contrast Ubuntu Bold (700) + Work Sans Light (300)
  + Ubuntu Mono typography. Activate this skill before creating ANY artifact,
  generative_ui HTML widget, dashboard, web/mobile application, chart, presentation,
  or Mermaid diagram unless the user explicitly specifies another design system.
design_system:
  name: "Material 3 Serene Blue"
  base_architecture: "Google Material Design 3 (M3 Baseline)"
  default_mode: "dark"
  colors:
    palette:
      pure_white: "#FFFFFF"
      pure_black: "#000000"
      dark_grey: "#1E2225"
      platinum: "#E7ECEF"
      dusk_blue: "#274C77"
      steel_blue: "#6096BA"
      icy_blue: "#A3CEF1"
      grey_olive: "#8B8C89"
      red: "#D9383A"
      orange: "#E67E22"
      yellow: "#F5B041"
      green: "#2E8B57"
      purple: "#7D5BA6"
    dark:
      background: "#000000"
      on_background: "#E7ECEF"
      surface: "#1E2225"
      surface_dim: "#14171A"
      surface_container_lowest: "#0D0F11"
      surface_container_low: "#1E2225"
      surface_container: "#23292E"
      surface_container_high: "#293138"
      surface_container_highest: "#313B44"
      on_surface: "#E7ECEF"
      on_surface_variant: "#8B8C89"
      primary: "#A3CEF1"
      on_primary: "#1E2225"
      primary_container: "#274C77"
      on_primary_container: "#E7ECEF"
      secondary: "#6096BA"
      on_secondary: "#000000"
      secondary_container: "#1F364D"
      on_secondary_container: "#A3CEF1"
      tertiary: "#7D5BA6"
      on_tertiary: "#FFFFFF"
      outline: "#8B8C89"
      outline_variant: "#383D42"
    light:
      background: "#E7ECEF"
      on_background: "#1E2225"
      surface: "#FFFFFF"
      surface_container_lowest: "#FFFFFF"
      surface_container_low: "#F4F7F9"
      surface_container: "#DCE3E8"
      surface_container_high: "#CFD9E0"
      surface_container_highest: "#C2CED7"
      on_surface: "#1E2225"
      on_surface_variant: "#5C605E"
      primary: "#274C77"
      on_primary: "#FFFFFF"
      primary_container: "#A3CEF1"
      on_primary_container: "#1E2225"
      secondary: "#6096BA"
      on_secondary: "#FFFFFF"
      secondary_container: "#D4E7F7"
      on_secondary_container: "#274C77"
      tertiary: "#7D5BA6"
      on_tertiary: "#FFFFFF"
      outline: "#8B8C89"
      outline_variant: "#C5CCD1"
    semantic:
      error: "#D9383A"
      on_error: "#FFFFFF"
      warning: "#E67E22"
      caution: "#F5B041"
      success: "#2E8B57"
      highlight: "#7D5BA6"
  typography:
    display: "'Ubuntu', 'Work Sans', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    sans: "'Work Sans', 'Ubuntu', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif"
    mono: "'Ubuntu Mono', 'Roboto Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace"
    scale:
      display_large: { font: "display", size: "72px", line_height: "80px", weight: "700", tracking: "-0.5px" }
      display_medium: { font: "display", size: "58px", line_height: "66px", weight: "700", tracking: "-0.35px" }
      display_small: { font: "display", size: "48px", line_height: "56px", weight: "700", tracking: "-0.25px" }
      headline_large: { font: "display", size: "42px", line_height: "50px", weight: "700", tracking: "-0.2px" }
      headline_medium: { font: "display", size: "38px", line_height: "46px", weight: "700", tracking: "-0.15px" }
      headline_small: { font: "display", size: "30px", line_height: "38px", weight: "700", tracking: "-0.1px" }
      title_large: { font: "display", size: "26px", line_height: "34px", weight: "700", tracking: "0px" }
      title_medium: { font: "display", size: "21px", line_height: "28px", weight: "700", tracking: "0.1px" }
      title_small: { font: "display", size: "17px", line_height: "24px", weight: "500", tracking: "0.1px" }
      body_large: { font: "sans", size: "20px", line_height: "30px", weight: "300", tracking: "0.15px" }
      body_medium: { font: "sans", size: "17px", line_height: "27px", weight: "300", tracking: "0.15px" }
      body_small: { font: "sans", size: "15px", line_height: "23px", weight: "300", tracking: "0.2px" }
      label_large: { font: "display", size: "16px", line_height: "22px", weight: "500", tracking: "0.15px" }
      label_medium: { font: "display", size: "14px", line_height: "20px", weight: "500", tracking: "0.4px" }
      label_small: { font: "display", size: "13px", line_height: "18px", weight: "500", tracking: "0.4px" }
  spacing:
    base_unit: "4px"
    xs: "4px"
    sm: "8px"
    md: "16px"
    lg: "24px"
    xl: "32px"
    xxl: "48px"
  radii:
    none: "0px"
    xs: "4px"
    sm: "8px"
    md: "12px"
    lg: "16px"
    xl: "28px"
    full: "9999px"
  elevation:
    level_0: "none"
    level_1: "0 1px 2px 0 rgba(0, 0, 0, 0.45), 0 1px 3px 1px rgba(0, 0, 0, 0.25)"
    level_2: "0 2px 4px 0 rgba(0, 0, 0, 0.50), 0 3px 8px 2px rgba(0, 0, 0, 0.28)"
    level_3: "0 4px 8px 3px rgba(0, 0, 0, 0.35), 0 1px 3px 0 rgba(0, 0, 0, 0.50)"
    level_4: "0 6px 12px 4px rgba(0, 0, 0, 0.38), 0 2px 4px 0 rgba(0, 0, 0, 0.55)"
---

# Material 3 Serene Blue (`DESIGN.md` Specification)

This specification follows the Google `DESIGN.md` 8-Canonical-Section format and defines the mandatory visual language for all artifacts generated in Antigravity.

---

## 1. Overview
**Material 3 Serene Blue** pairs Google Material Design 3 (M3 Baseline) structural ergonomics, pure tonal elevation, and token architecture with the **Serene Blue** color palette (*"Misty blue, tranquil navy, and gentle silver evoke crisp air, introspection, and peaceful clarity"*) and a high-contrast typographic hierarchy (**Ubuntu Bold 700** titles + **Work Sans Light 300** body prose + **Ubuntu Mono** tabular code).
- **Dark-First Adaptive Philosophy:** Interfaces default to a calm, high-contrast dark theme anchored by a **Pure Black (`#000000`)** canvas and **Dark Grey (`#1E2225`)** tonal containers, illuminated by **Icy Blue (`#A3CEF1`)**, **Steel Blue (`#6096BA`)**, and **Dusk Blue (`#274C77`)** interactive elements with **Platinum (`#E7ECEF`)** typography.
- **Universal Scope:** Applies to all HTML/Generative UI widgets, dashboards, web/mobile apps, charts, Markdown artifacts, presentations, and Mermaid diagrams.

---

## 2. Colors

### Core Palette Reference
| Token Name | Hex | Role & Usage |
| :--- | :--- | :--- |
| **Platinum** | `#E7ECEF` | Dark Mode primary text (`on-surface`); Light Mode primary page background (`background`). |
| **Dusk Blue** | `#274C77` | Dark Mode primary container (`primary-container`); Light Mode primary CTA & active accent (`primary`). |
| **Steel Blue** | `#6096BA` | Secondary accent across both modes (`secondary`), secondary actions, active indicators, and chart series #2. |
| **Icy Blue** | `#A3CEF1` | Dark Mode primary CTA & focus accent (`primary`); Light Mode primary container & selection highlight (`primary-container`). |
| **Grey Olive** | `#8B8C89` | Muted text, captions, icons, and secondary metadata (`on-surface-variant`), plus subtle outlines when required. |
| **Pure Black** | `#000000` | Dark Mode foundational page canvas (`background`) and deepest contrast text on bright accents. |
| **Dark Grey** | `#1E2225` | Dark Mode base elevated card surface (`surface` / `surface-container-low`); Light Mode primary body text (`on-surface`). |
| **Pure White** | `#FFFFFF` | Light Mode elevated card surface (`surface-container-lowest`) and high-contrast foreground text on dark badges/buttons. |

### Curated Semantic & Status Accents
| Semantic Role | Hex | Dark Mode Container (18% Tonal Tint) | Intended Usage |
| :--- | :--- | :--- | :--- |
| **Error (Red)** | `#D9383A` | `rgba(217, 56, 58, 0.18)` | Destructive actions, validation errors, critical alerts, negative deltas. |
| **Warning (Orange)** | `#E67E22` | `rgba(230, 126, 34, 0.18)` | Important warnings, degraded service states, attention required. |
| **Caution (Yellow)** | `#F5B041` | `rgba(245, 176, 65, 0.18)` | Non-blocking notices, pending states, bookmark/star highlights. |
| **Success (Green)** | `#2E8B57` | `rgba(46, 139, 87, 0.18)` | Completed states, healthy indicators, positive trends. |
| **Highlight (Purple)** | `#7D5BA6` | `rgba(125, 91, 166, 0.18)` | Tertiary M3 accent (`tertiary`), AI/experimental features, special tags, chart series #3. |

---

## 3. Typography (High-Contrast Hierarchy: Ubuntu Bold + Work Sans Light + Ubuntu Mono)

To achieve a bold, unmistakable visual hierarchy and comfortable readability across desktop and web interfaces:
- **Google Fonts Import:**
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Ubuntu+Mono:ital,wght@0,400;0,700;1,400;1,700&family=Ubuntu:ital,wght@0,300;0,400;0,500;0,700;1,300;1,400;1,500;1,700&family=Work+Sans:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400;1,600&display=swap" rel="stylesheet" />
  ```
- **Font Family Stacks with Graceful Cross-Platform Fallbacks:**
  - **Display, Headlines, Titles & Pill Buttons (`--font-display`):**
    `'Ubuntu', 'Work Sans', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
  - **Main Body Prose (`--font-sans`):**
    `'Work Sans', 'Ubuntu', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif`
  - **Code & Tabular Metrics (`--font-mono`):**
    `'Ubuntu Mono', 'Roboto Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace`
- **Hierarchy & Weight Contrast Rules:**
  - **Hero & Main Section Titles (`Display` & `Headline`):** Rendered in **Ubuntu Bold (`font-weight: 700`)** at larger sizes (`58px/66px` for Hero Display, `38px/46px` for Section Headlines, `30px/38px` for Sub-sections).
  - **Card & Modal Titles (`Title Large` & `Title Medium`):** Rendered in **Ubuntu Bold (`font-weight: 700`)** at `26px/34px` and `21px/28px`.
  - **Main Body Text (`Body Large`, `Body Medium`, `Body Small`):** Rendered in **Work Sans Light (`font-weight: 300`)** at comfortable reading sizes (`20px/30px` lead paragraphs, `17px/27px` default body copy, `15px/23px` supporting card copy, max line width `65ch`). Inline `<strong>`/`<b>` jumps to `font-weight: 600`.
  - **Buttons, Tabs & Chips (`Label Large` & `Label Medium`):** Rendered in **Ubuntu Medium (`font-weight: 500`)** at `16px/22px` (buttons) and `14px/20px` (badges/chips).

---

## 4. Layout
- **4px Spatial Grid:** All padding, gaps, and margins must be multiples of `4px` (`4px`, `8px`, `12px`, `16px`, `24px`, `32px`, `48px`).
- **M3 Canonical Responsive Breakpoints:**
  - **Compact (`< 600px`):** Single-column layout, `16px` horizontal screen margin, bottom navigation or compact top bar.
  - **Medium (`600px – 839px`):** 8-column grid, `24px` margins, `16px` gutters, navigation rail.
  - **Expanded (`>= 840px`):** 12-column grid, `24px` margins and `24px` gutters, max container width `1360px`, persistent navigation drawer or top pill bar.
- **Touch & Click Targets:** Interactive buttons maintain a minimum height of `44px` with `0 26px` horizontal padding.

---

## 5. Elevation and Depth
Uses **Pure Material 3 Tonal Elevation** (no `1px` structural borders on standard filled or elevated cards):
- **Dark Mode Tonal Surface Ladder (Default):**
  - **Canvas (Level 0):** `#000000` (Pure Black)
  - **Surface Container Lowest (Recessed Wells / Code Tracks):** `#0D0F11`
  - **Surface Container Low (Level 1 — Standard Elevated Cards):** `#1E2225` (Dark Grey) + `elevation.level_1` shadow
  - **Surface Container (Level 2 — Filled Cards / Navigation Bars / Inputs):** `#23292E` + `elevation.level_2` shadow
  - **Surface Container High (Level 3 — Modals / Dialogs / Hover Cards):** `#293138` + `elevation.level_3` shadow
  - **Surface Container Highest (Level 4/5 — Tooltips / Toasts / Active Popovers):** `#313B44` + `elevation.level_4` shadow
- **Light Mode Tonal Surface Ladder:**
  - **Canvas (Level 0):** `#E7ECEF` (Platinum)
  - **Elevated Cards:** `#FFFFFF` (Pure White) with soft ambient M3 shadow (`0 1px 3px rgba(30, 34, 37, 0.10), 0 1px 2px rgba(30, 34, 37, 0.08)`).
  - **Filled Tonal Containers:** `#DCE3E8` (`surface_container`) and `#CFD9E0` (`surface_container_high`).

---

## 6. Shapes
Strictly follows the **Official Material 3 Baseline 7-Step Shape Scale**:
- **`none` (`0px`):** Full-bleed banners, top app bars, data table rows.
- **`xs` (`4px`):** Text inputs (Filled & Outlined), checkboxes, autocomplete menus, tooltips.
- **`sm` (`8px`):** Filter chips, segmented small controls, code blocks.
- **`md` (`12px`):** Standard Cards (Elevated, Filled, and Outlined), inline panels, list containers.
- **`lg` (`16px`):** Floating Action Buttons (FABs), navigation drawers, large media containers.
- **`xl` (`28px`):** Dialogs, modals, bottom sheets, hero showcase cards.
- **`full` (`9999px`):** All standard M3 Buttons (Filled, Tonal, Outlined, Text), status pills, switches, and search bars.

---

## 7. Components

### Buttons (Full-Pill `9999px`, Height `44px`, Padding `0 26px`, Ubuntu Medium `16px`)
- **Filled Button (Primary CTA):**
  - *Dark Mode:* Background `#A3CEF1` (Icy Blue), Text `#1E2225` (Dark Grey), Hover brightness `+6%` with `elevation.level_2`.
  - *Light Mode:* Background `#274C77` (Dusk Blue), Text `#FFFFFF` (Pure White).
- **Filled Tonal Button (Secondary CTA):**
  - *Dark Mode:* Background `#274C77` (Dusk Blue), Text `#E7ECEF` (Platinum).
  - *Light Mode:* Background `#A3CEF1` (Icy Blue), Text `#1E2225` (Dark Grey).
- **Outlined Button:** Transparent background, `1px solid #8B8C89` (Grey Olive), Text `#A3CEF1` (Dark) / `#274C77` (Light).
- **Text Button:** Transparent background, no border, padding `0 16px`, Text `#A3CEF1` (Dark) / `#274C77` (Light).

### Cards (`12px` Medium Radius, Padding `24px`, No Border by Default)
- **Elevated Card (Default):** Background `#1E2225` (Dark) / `#FFFFFF` (Light), `border: none`, `box-shadow: elevation.level_1`.
- **Filled Tonal Card:** Background `#23292E` (Dark) / `#DCE3E8` (Light), `border: none`, `box-shadow: none`.
- **Outlined Card (Use ONLY when explicitly grouping non-elevated items):** Background `#1E2225` (Dark) / `#FFFFFF` (Light), `border: 1px solid #383D42` (Dark) / `1px solid #C5CCD1` (Light).

### Text Inputs (`4px` Extra-Small Radius, Height `52px`)
- **M3 Filled Input:** Background `#23292E` (Dark) / `#DCE3E8` (Light), `4px 4px 0 0` top-rounded corners with a `1px` bottom border in `#8B8C89` that animates to `2px solid #A3CEF1` (Dark) / `#274C77` (Light) on focus.
- **M3 Outlined Input:** Transparent surface, `4px` radius on all corners, `1px solid #8B8C89` border (`2px solid #A3CEF1` on focus).

### Charts & Data Visualizations
Use this exact ordered 6-color series for charts (Canvas, SVG, Chart.js, D3):
1. `#A3CEF1` (Icy Blue — Primary series)
2. `#6096BA` (Steel Blue — Secondary series)
3. `#7D5BA6` (Highlight Purple — Tertiary series)
4. `#2E8B57` (Success Green — Fourth series)
5. `#F5B041` (Caution Yellow — Fifth series)
6. `#E67E22` (Warning Orange — Sixth series)
*(Use `#D9383A` Red exclusively for anomalies, errors, or threshold breaches; use `#8B8C89` Grey Olive for axis labels and baseline comparisons.)*

### Mermaid Diagrams (Mandatory Directive for Markdown Artifacts)
Whenever you write a `mermaid` diagram in a Markdown artifact or chat response, prepend this `%%{init: ...}%%` block so it renders in Material 3 Serene Blue (Dark-First):

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'darkMode': true,
    'background': '#000000',
    'primaryColor': '#274C77',
    'primaryTextColor': '#E7ECEF',
    'primaryBorderColor': '#6096BA',
    'secondaryColor': '#1E2225',
    'secondaryTextColor': '#E7ECEF',
    'secondaryBorderColor': '#8B8C89',
    'tertiaryColor': '#293138',
    'tertiaryTextColor': '#A3CEF1',
    'tertiaryBorderColor': '#7D5BA6',
    'lineColor': '#6096BA',
    'textColor': '#E7ECEF',
    'mainBkg': '#1E2225',
    'nodeBorder': '#6096BA',
    'clusterBkg': '#14171A',
    'clusterBorder': '#274C77',
    'fontFamily': 'Ubuntu, Work Sans, Roboto, Google Sans, system-ui, sans-serif'
  }
}}%%
flowchart LR
  A["Primary Node (#274C77)"] --> B["Surface Node (#1E2225)"]
```

### Antigravity `generative_ui` HTML Artifact Boilerplate
When building HTML artifacts (`generative_ui`), use the allowlisted Tailwind script and configure the M3 Serene Blue tokens and Ubuntu + Work Sans typography hierarchy directly:

```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <link href="https://fonts.googleapis.com/css2?family=Ubuntu+Mono:wght@400;700&family=Ubuntu:wght@400;500;700&family=Work+Sans:wght@300;400;600&display=swap" rel="stylesheet" />
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            display: ['Ubuntu', 'Work Sans', 'Roboto', 'Google Sans', 'system-ui', 'sans-serif'],
            sans: ['Work Sans', 'Ubuntu', 'Roboto', 'Google Sans', 'system-ui', 'sans-serif'],
            mono: ['Ubuntu Mono', 'Roboto Mono', 'ui-monospace', 'monospace'],
          },
          colors: {
            m3: {
              black: '#000000',
              white: '#FFFFFF',
              darkgrey: '#1E2225',
              platinum: '#E7ECEF',
              dusk: '#274C77',
              steel: '#6096BA',
              icy: '#A3CEF1',
              olive: '#8B8C89',
              surface: '#1E2225',
              surface2: '#23292E',
              surface3: '#293138',
              surface4: '#313B44',
              red: '#D9383A',
              orange: '#E67E22',
              yellow: '#F5B041',
              green: '#2E8B57',
              purple: '#7D5BA6',
            }
          },
          borderRadius: {
            'm3-xs': '4px',
            'm3-sm': '8px',
            'm3-md': '12px',
            'm3-lg': '16px',
            'm3-xl': '28px',
          },
          boxShadow: {
            'm3-1': '0 1px 2px 0 rgba(0,0,0,0.45), 0 1px 3px 1px rgba(0,0,0,0.25)',
            'm3-2': '0 2px 4px 0 rgba(0,0,0,0.50), 0 3px 8px 2px rgba(0,0,0,0.28)',
            'm3-3': '0 4px 8px 3px rgba(0,0,0,0.35), 0 1px 3px 0 rgba(0,0,0,0.50)',
          }
        }
      }
    }
  </script>
</head>
<body class="bg-[#000000] text-[#E7ECEF] font-sans font-light text-[17px] leading-[27px] antialiased p-4 m-0">
  <!-- Elevated M3 Card (12px radius, tonal surface #1E2225, no 1px border) -->
  <div class="bg-m3-surface rounded-m3-md shadow-m3-1 p-6 space-y-4">
    <div class="flex items-center justify-between gap-4">
      <div>
        <h2 class="font-display text-[26px] leading-[34px] font-bold text-m3-platinum">System Overview</h2>
        <p class="font-sans font-light text-[15px] leading-[23px] text-m3-olive">Material 3 Serene Blue • Ubuntu Bold + Work Sans Light</p>
      </div>
      <!-- M3 Full-Pill Primary Button -->
      <button class="font-display h-11 px-6 rounded-full bg-m3-icy text-m3-darkgrey text-[16px] font-medium tracking-[0.1px] hover:brightness-105 transition">
        Primary Action
      </button>
    </div>
  </div>
</body>
</html>
```

---

## 8. Do's and Don'ts

- **DO** default to Dark Mode (`#000000` canvas with `#1E2225` tonal cards and `#E7ECEF` text) while supporting Light Mode (`#E7ECEF` canvas with `#FFFFFF` cards and `#274C77` primary buttons).
- **DO** enforce bold typographic hierarchy: **Ubuntu Bold (`700`)** at larger sizes (`38px+` headlines, `26px` card titles) paired with thinner **Work Sans Light (`300`)** at comfortable reading sizes (`17px/27px` body) and cross-platform fallbacks (`Roboto`, `Google Sans`, `system-ui`).
- **DO** use **Pure M3 Tonal Elevation** (`#1E2225` → `#23292E` → `#293138` → `#313B44`) and soft ambient shadows to separate layers without adding `1px` borders to cards.
- **DO** use full-pill (`9999px`) shapes for all buttons/badges and `12px` (`radii.md`) for cards.
- **DO** theme every Mermaid diagram and chart using the Serene Blue + semantic accent hex codes above.
- **DON'T** invent random Tailwind grays (`slate-*`, `zinc-*`, `gray-*`) or default indigo/blue accents (`indigo-500`, `blue-600`).
- **DON'T** place `1px solid` borders around standard Elevated or Filled cards.
- **DON'T** use `#274C77` (Dusk Blue) as raw text directly on `#000000` or `#1E2225` backgrounds (insufficient contrast); use `#A3CEF1` (Icy Blue) or `#6096BA` (Steel Blue) for colored text/links on dark surfaces.
