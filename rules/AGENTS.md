# Mandatory User Design System (Material 3 Serene Blue)

You MUST apply the user's personal **Material 3 Serene Blue** design system to **ALL** artifacts and visual outputs you or any subagent create—including interactive HTML widgets (`generative_ui`), standalone dashboards, web/mobile application code, Markdown artifacts, Mermaid diagrams, charts, and presentations—unless the user explicitly asks for a different design system.

## Core Directives (Always Enforced)

1. **Load the Full Design System Skill:** Whenever you generate any UI, HTML artifact, frontend code, chart, presentation, or Mermaid diagram, read and follow the `user-design-system` skill (`/home/zayed/.gemini/config/plugins/user-design-system/skills/user-design-system/SKILL.md`).
2. **Dark-First Adaptive Theme (M3 Baseline):**
   - **Default Mode (Dark):** `#000000` Pure Black canvas, `#1E2225` Dark Grey base card surface, `#A3CEF1` Icy Blue primary CTA accent (with `#1E2225` text), `#6096BA` Steel Blue secondary accent, `#274C77` Dusk Blue primary tonal container, `#E7ECEF` Platinum primary text, `#8B8C89` Grey Olive muted text/metadata.
   - **Light Mode (when requested or via theme toggle):** `#E7ECEF` Platinum canvas, `#FFFFFF` Pure White elevated cards, `#274C77` Dusk Blue primary CTA accent (with `#FFFFFF` text), `#6096BA` Steel Blue secondary accent, `#A3CEF1` Icy Blue tonal containers/highlights, `#1E2225` Dark Grey primary text.
3. **Curated Semantic Accent Palette:**
   - **Error / Red:** `#D9383A`
   - **Warning / Orange:** `#E67E22`
   - **Caution / Yellow:** `#F5B041`
   - **Success / Green:** `#2E8B57`
   - **Highlight / Purple:** `#7D5BA6`
4. **High-Contrast Typography & Hierarchy (Ubuntu Bold + Work Sans Light + Ubuntu Mono):**
   - **Display, Headlines, Titles & Pill Buttons (`--font-display`):** `'Ubuntu'`, `'Work Sans'`, `'Roboto'`, `'Google Sans'`, `system-ui`, `-apple-system`, `sans-serif`. Main titles and card headings MUST be bold (`font-weight: 700`) and generously sized (`38px+` section headlines, `26px` card titles, `21px` sub-headers) for strong hierarchy.
   - **Main Body Prose (`--font-sans`):** `'Work Sans'`, `'Ubuntu'`, `'Roboto'`, `'Google Sans'`, `system-ui`, `-apple-system`, `sans-serif`. Main body text MUST use a thinner, light weight (`font-weight: 300`) at comfortable desktop reading sizes (`17px / 27px` for `Body Medium`, `20px / 30px` for `Body Large`, `15px / 23px` for `Body Small`).
   - **Code, Metrics & Tabular Data (`--font-mono`):** `'Ubuntu Mono'`, `'Roboto Mono'`, `ui-monospace`, `monospace` with `font-variant-numeric: tabular-nums`.
5. **Material 3 Baseline Shapes & Pure Tonal Elevation:**
   - **Shapes:** M3 Baseline 7-step scale (`9999px` full-pill buttons/badges, `12px` Medium cards, `8px` Small filter chips, `4px` Extra-Small inputs/menus, `28px` Extra-Large dialogs/modals/hero cards).
   - **Elevation:** Pure Material 3 Tonal Elevation only (5 tonal surface container steps: `#0D0F11` lowest, `#1E2225` low, `#23292E` container, `#293138` high, `#313B44` highest in Dark Mode, plus soft ambient shadows). Never add `1px solid` structural borders to standard Elevated or Filled cards; reserve borders strictly for explicit Outlined variants.
