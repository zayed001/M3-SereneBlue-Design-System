# Material 3 Serene Blue — Design System (`DESIGN.md` & Antigravity Global Plugin)

**Material 3 Serene Blue** is a Dark-First Adaptive design system combining **Google Material Design 3 (M3 Baseline)** architecture and pure tonal elevation with the **Serene Blue** color palette, curated semantic status accents, and a high-contrast typographic hierarchy (**Ubuntu Bold 700** titles + **Work Sans Light 300** body prose + **Ubuntu Mono** code/metrics).

It is packaged both as a standard Google **`DESIGN.md`** manifest for AI coding agents and as a ready-to-install **Google Antigravity Global Plugin** (`plugin.json` + Always-On `rules/AGENTS.md` + `skills/user-design-system/SKILL.md`).

---

## Repository Structure

```text
M3-SereneBlue-Design-System/
├── DESIGN.md                                         # Root DESIGN.md specification (YAML Tokens + 8 Canonical Sections)
├── plugin.json                                       # Antigravity Plugin manifest
├── assets/
│   └── logo.svg                                      # Material 3 Serene Blue plugin icon
├── rules/
│   └── AGENTS.md                                     # Always-On Global Rule enforced across all agents & subagents
├── skills/
│   └── user-design-system/
│       └── SKILL.md                                  # Antigravity Design System Skill & boilerplates
└── examples/
    ├── material-3-serene-blue-showcase.html          # Interactive HTML showcase with Dark/Light Mode toggle
    ├── material-3-serene-blue.css                    # Complementary CSS token & M3 component stylesheet
    ├── Material_3_Serene_Blue_Foundations.pptx       # 7-slide 16:9 PowerPoint / Google Slides presentation
    └── Material_3_Serene_Blue_Foundations.odp        # 7-slide 16:9 OpenDocument Presentation (.odp)
```

---

## Core Palette & Semantic Tokens

| Token Name | Hex | Role & Usage |
| :--- | :--- | :--- |
| **Platinum** | `#E7ECEF` | Dark Mode primary text (`on-surface`); Light Mode primary page canvas (`background`). |
| **Dusk Blue** | `#274C77` | Dark Mode primary tonal container (`primary-container`); Light Mode primary CTA accent (`primary`). |
| **Steel Blue** | `#6096BA` | Secondary accent across both modes (`secondary`), diagram connectors, & chart series #2. |
| **Icy Blue** | `#A3CEF1` | Dark Mode primary CTA & focus accent (`primary`); Light Mode primary tonal container (`primary-container`). |
| **Grey Olive** | `#8B8C89` | Muted text, captions, icons, metadata (`on-surface-variant`), & outlined strokes. |
| **Pure Black** | `#000000` | Dark Mode foundational page canvas (`background`, Level 0). |
| **Dark Grey** | `#1E2225` | Dark Mode base elevated card surface (`surface`, Level 1); Light Mode primary text (`on-surface`). |
| **Pure White** | `#FFFFFF` | Light Mode elevated card surface (`surface-container-lowest`) & high-contrast badge foreground. |
| **Error / Red** | `#D9383A` | Destructive actions, validation errors, critical alerts, & anomaly spikes. |
| **Warning / Orange** | `#E67E22` | Important warnings, degraded service states, & chart series #6. |
| **Caution / Yellow** | `#F5B041` | Non-blocking notices, pending review states, & chart series #5. |
| **Success / Green** | `#2E8B57` | Completed states, healthy indicators, positive deltas, & chart series #4. |
| **Highlight / Purple** | `#7D5BA6` | M3 Tertiary role (`tertiary`), AI insights, special tags, & chart series #3. |

---

## High-Contrast Typography Hierarchy

- **Display, Headlines, Titles & Pill Buttons (`--font-display`):**
  `'Ubuntu', 'Work Sans', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
  - **Titles & Headings:** Bold (`font-weight: 700`) at larger desktop scales (`58px/66px` Display Medium, `38px/46px` Headline Medium, `26px/34px` Title Large, `21px/28px` Title Medium).
- **Main Body Prose (`--font-sans`):**
  `'Work Sans', 'Ubuntu', 'Roboto', 'Google Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif`
  - **Body Copy:** Light (`font-weight: 300`) for pronounced hierarchy contrast and comfortable reading (`20px/30px` Body Large, `17px/27px` Body Medium, `15px/23px` Body Small).
- **Code & Tabular Metrics (`--font-mono`):**
  `'Ubuntu Mono', 'Roboto Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace` (`font-variant-numeric: tabular-nums`).

---

## Installation into Google Antigravity

Clone this repository directly into your global Antigravity plugins directory (`~/.gemini/config/plugins/`):

```bash
git clone https://github.com/zayed001/M3-SereneBlue-Design-System.git ~/.gemini/config/plugins/user-design-system
```
