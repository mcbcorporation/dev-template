# McB OS — Brand & UI Basics

This file is the brand reference for any UI built from this template. Load it
as a rule before styling a web app, dashboard, or generated document for
McB OS or any MCB operating company.

**Where these values come from.** The McB OS app (`mcbcorporation/mcb-os-ui`)
is built on the **Bush Construction Design System**
(`src/design-system/styles.css` and `tokens/`) with McB OS overrides layered
on top (`src/design-system/mcbos-overrides.css`). Values below are copied
from those files. When in doubt, those files win over this one; if they
change, update this file.

## Which brand applies

| Building for | Use |
|---|---|
| McB OS itself, or an internal tool that lives in/next to McB OS | **McB OS tokens** (below): Kelly Green primary |
| BCC | Bush Construction Design System (same palette; deep green `#046838` as the brand anchor) |
| MCB, MCI, CEC, LMM | Shared MCB palette. Lime is for **BCC and CEC only** (company brand template, 2026-09-15). |
| OMW | OMW guidelines are expected but not available yet. Use McB OS tokens and flag it. |
| RMT | Guidelines coming later. Use McB OS tokens and flag it. |

**Anything external-facing** (client portals, public web content, anything a
customer or partner sees) gets checked with Marketing before it goes live.

## Color

### Brand palette (Bush Construction Design System)

| Token | Hex | Role |
|---|---|---|
| `--green-900` | `#046838` | Deep green, logo / BCC brand anchor |
| `--green-500` | `#41ad49` | Kelly Green, **McB OS primary** |
| `--green-400` | `#15b363` | Bright green |
| `--lime-500` | `#99cc33` | Lime accent. Sparing: highlights, active markers. **Never text on white.** |
| `--teal-900` | `#006766` | Teal, secondary / informational |
| `--teal-700` | `#007c66` | Teal, links on hover, info |
| `--ink-900` | `#2d2d2d` | Text |
| `--paper-100` | `#eff0eb` | Page background (paper) |
| `--stone-400` | `#b9b6af` | Muted borders |

### McB OS overrides (what the app actually renders)

- **Primary is Kelly Green `#41AD49`**, a deliberate override of the design
  system's deep-green anchor. Hover is `#056839`.
- **Sidebar is dark:** background `#1a1a1a`, text `#e8e8e6`, muted `#9a9890`.
- **Page** `#f4f4f0`, **cards** white with `#e2e2de` borders.
- **Text:** primary `#1a1a1a`, secondary `#5a5a58`, muted `#8a8a88`.
- **Teal is decorative only** in McB OS now.

### Status colors (McB OS)

Tool status reads as a plain green / gray / yellow scale (Ryan's call,
2026-08-18). Use these for `active`, `in-development`, `at-risk` everywhere
a tool status is shown, so tools match McB OS's own Roadmap and catalog.

| Status | Background | Text | Border |
|---|---|---|---|
| `active` | `rgba(65,173,73,.12)` | `#2a7a30` | `rgba(65,173,73,.3)` |
| `in-development` | `rgba(90,90,88,.12)` | `#5a5a58` | `rgba(90,90,88,.3)` |
| `at-risk` | `rgba(245,158,11,.14)` | `#92580a` | `rgba(245,158,11,.35)` |

## Typography

| Role | Font | Notes |
|---|---|---|
| Headings (McB OS) | Roboto | McB OS uses Roboto, not Roboto Condensed |
| Headlines / section headers (design system) | Roboto Condensed | Section header role is uppercase, letter-spaced `0.12em` |
| Body | Open Sans | 16px, line-height 1.55 |
| Numbers | Roboto Slab | **Numbers only:** KPI values, metrics, currency, percentages |

All loaded from Google Fonts. Always include a fallback stack
(`system-ui, sans-serif`; `serif` for Roboto Slab).

## Shape, spacing, motion

- **Shape:** squared-off, echoing the boxed logo. Radii `3px` / `6px` /
  `10px`; pills only for tags and badges. 1px subtle borders, soft low
  shadows.
- **Spacing:** 4px base scale: `4, 8, 12, 16, 24, 32, 48, 64`.
- **Controls:** 32 / 40 / 48px tall.
- **Backgrounds:** flat paper or flat brand green. No gradients or textures.
- **Motion:** 120–160ms ease-out color/opacity transitions. No bounce or
  scale effects.
- **Focus:** 2px outline in `--focus-ring` (`#41ad49`), offset 2px.
- **Icons:** Lucide, outline, 1.75px stroke, 16–20px, `currentColor`. No
  emoji or unicode glyph icons. (Stand-in until a brand icon set exists.)

## Voice

Confident, plain-spoken, trade-professional. Sentence case everywhere except
section headers. No emoji. Numbers as figures. No marketing superlatives.

## Starter CSS

Copy this into your app root. Don't hardcode hex values in components.

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700;900&family=Open+Sans:wght@400;600;700&family=Roboto+Slab:wght@400;700&display=swap');

:root {
  /* Palette */
  --green-900: #046838;
  --green-500: #41ad49;
  --lime-500: #99cc33;
  --teal-700: #007c66;
  --ink-900: #2d2d2d;
  --paper-100: #eff0eb;
  --stone-400: #b9b6af;

  /* McB OS semantic */
  --brand: var(--green-500);
  --brand-hover: #056839;
  --text-on-brand: #ffffff;
  --page-bg: #f4f4f0;
  --card-bg: #ffffff;
  --card-border: #e2e2de;
  --text-primary: #1a1a1a;
  --text-secondary: #5a5a58;
  --text-muted: #8a8a88;
  --focus-ring: var(--green-500);

  /* Status */
  --status-active-bg: rgba(65, 173, 73, 0.12);
  --status-active-text: #2a7a30;
  --status-dev-bg: rgba(90, 90, 88, 0.12);
  --status-dev-text: #5a5a58;
  --status-risk-bg: rgba(245, 158, 11, 0.14);
  --status-risk-text: #92580a;

  /* Type */
  --font-heading: 'Roboto', system-ui, sans-serif;
  --font-body: 'Open Sans', system-ui, sans-serif;
  --font-slab: 'Roboto Slab', serif;

  /* Shape & spacing */
  --radius-sm: 3px;
  --radius-md: 6px;
  --radius-lg: 10px;
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
  --space-5: 24px; --space-6: 32px; --space-7: 48px; --space-8: 64px;
}
```

## Open questions

- **Two values for "the same" green and lime.** The design system's deep
  green is `#046838` and its lime is `#99cc33`. The company brand template
  (2026-09-15) lists Bush Green as `#056839` and Lime as `#91c33f`. McB OS
  uses `#056839` for hover. Which pair is canonical?
- **Should company tools match McB OS (Kelly Green) or their own company
  brand?** This file assumes internal tools match McB OS, and BCC-branded
  work follows the BCC design system.
- **Logo files** — where tools should pull them from.

Raise anything not covered here with the McB OS team (Ryan Swanson /
Michael Johnson).
