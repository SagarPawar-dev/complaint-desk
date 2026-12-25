---
name: Complaint Desk
description: The Registrar's Ledger — a calm, archival-paper and deep-pine design system for university grievance redressal.
colors:
  paper-canvas: "#F7F5F0"
  ledger-surface: "#FFFFFF"
  folio-tint: "#EDEAE2"
  table-well: "#F2EFE9"
  border-default: "#D8D3C8"
  border-subtle: "#E8E4DA"
  border-strong: "#858074"
  ink-primary: "#1B2420"
  ink-secondary: "#4A5650"
  ink-muted: "#5F6B64"
  library-pine: "#17332C"
  library-pine-deep: "#0F241F"
  library-pine-link: "#1E5245"
  library-pine-soft: "#E2ECE8"
  sidebar-pine: "#132924"
  sidebar-pine-hover: "#1C3B33"
  sidebar-pine-active: "#21443B"
  sidebar-ink: "#C2D0CA"
  sidebar-ink-active: "#F4EFE6"
  sidebar-ink-label: "#95ABA2"
  burnished-terracotta: "#A64B2A"
  burnished-terracotta-deep: "#8B3D21"
  burnished-terracotta-ink: "#933F21"
  burnished-terracotta-soft: "#F7E9E2"
  status-pending-bg: "#FBF0D9"
  status-pending-ink: "#7C4A0A"
  status-pending-accent: "#A86A12"
  status-pending-border: "#E8CFA0"
  status-submitted-bg: "#E2EFF6"
  status-submitted-ink: "#1E4D6B"
  status-submitted-accent: "#2D6F96"
  status-submitted-border: "#BDD6E5"
  status-progress-bg: "#F3E8F0"
  status-progress-ink: "#6E3A63"
  status-progress-accent: "#8E4D80"
  status-progress-border: "#DDC2D6"
  status-resolved-bg: "#DFEFE7"
  status-resolved-ink: "#1A563E"
  status-resolved-accent: "#217353"
  status-resolved-border: "#B4D6C5"
  status-closed-bg: "#E9ECE9"
  status-closed-ink: "#49524D"
  status-closed-accent: "#636E68"
  status-closed-border: "#CBD2CD"
  status-rejected-bg: "#F9E5E3"
  status-rejected-ink: "#8E2620"
  status-rejected-border: "#E5BCB8"
  priority-low-bg: "#ECEEEB"
  priority-low-ink: "#4A5650"
  priority-low-border: "#D2D6D0"
  priority-medium-bg: "#E3EFF6"
  priority-medium-ink: "#214F6E"
  priority-medium-border: "#BFD6E6"
  priority-high-bg: "#FCE9DC"
  priority-high-ink: "#8F3D13"
  priority-high-border: "#ECC3A6"
  priority-urgent-bg: "#FBE4E5"
  priority-urgent-ink: "#8B1E24"
  priority-urgent-border: "#E8B8BA"
typography:
  display:
    fontFamily: "Crimson Pro, Georgia, Times New Roman, serif"
    fontSize: "2.75rem"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Crimson Pro, Georgia, Times New Roman, serif"
    fontSize: "2rem"
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: "-0.015em"
  title:
    fontFamily: "Crimson Pro, Georgia, Times New Roman, serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  card-title:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: "-0.005em"
  body:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "0em"
  body-sm:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0em"
  label:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.06em"
  mono-id:
    fontFamily: "JetBrains Mono, ui-monospace, SFMono-Regular, monospace"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.01em"
    fontFeature: "tnum"
rounded:
  xs: "3px"
  sm: "6px"
  md: "10px"
  lg: "14px"
  pill: "9999px"
spacing:
  1: "4px"
  2: "8px"
  3: "12px"
  4: "16px"
  5: "20px"
  6: "24px"
  8: "32px"
  10: "40px"
  12: "48px"
  16: "64px"
  20: "80px"
components:
  button-primary:
    backgroundColor: "{colors.library-pine}"
    textColor: "{colors.ledger-surface}"
    rounded: "{rounded.sm}"
    padding: "0 20px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.library-pine-deep}"
  button-accent:
    backgroundColor: "{colors.burnished-terracotta}"
    textColor: "{colors.ledger-surface}"
    rounded: "{rounded.sm}"
    padding: "0 20px"
    height: "44px"
  button-accent-hover:
    backgroundColor: "{colors.burnished-terracotta-deep}"
  button-secondary:
    backgroundColor: "{colors.ledger-surface}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "42px"
  button-secondary-hover:
    backgroundColor: "{colors.folio-tint}"
  badge-pending:
    backgroundColor: "{colors.status-pending-bg}"
    textColor: "{colors.status-pending-ink}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  badge-submitted:
    backgroundColor: "{colors.status-submitted-bg}"
    textColor: "{colors.status-submitted-ink}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  badge-in-progress:
    backgroundColor: "{colors.status-progress-bg}"
    textColor: "{colors.status-progress-ink}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  badge-resolved:
    backgroundColor: "{colors.status-resolved-bg}"
    textColor: "{colors.status-resolved-ink}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  badge-closed:
    backgroundColor: "{colors.status-closed-bg}"
    textColor: "{colors.status-closed-ink}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  card-ledger:
    backgroundColor: "{colors.ledger-surface}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.md}"
    padding: "24px"
  input-field:
    backgroundColor: "{colors.ledger-surface}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
    height: "44px"
---

# Design System: Complaint Desk

## Overview

**Creative North Star: "The Registrar's Ledger"**

Complaint Desk looks and behaves like a modern university registrar's record book — calm, durable, legible, and accountable. It trades glossy startup gradients, purple-blue AI palettes, and cold Tailwind slate defaults for warm archival paper, deep library pine, and burnished terracotta accents inspired by stitched ledgers, brass desk plaques, and inked case stamps.

The system serves two distinct jobs in one coherent visual world: welcoming clarity on the public portal and login screen, and high-trust operational scanability inside the student and administrator workspaces. Every surface favors crisp typography, hairline rules, honest flat fills, and verified WCAG 2.1 AA contrast over decorative shadows or motion noise.

**Key Characteristics:**
- Warm archival paper ground (`#F7F5F0`) with crisp white ledger sheets (`#FFFFFF`) and muted warm hairline borders (`#D8D3C8`).
- Authoritative dark Library Pine navigation rail (`#132924`) paired with Library Pine primary actions (`#17332C`) and restrained Burnished Terracotta secondary accents (`#A64B2A`).
- Scholarly serif headings (`Crimson Pro`) anchored by WCAG-first UI sans (`Atkinson Hyperlegible Next`) and tabular monospace ticket identifiers (`JetBrains Mono`).
- Five distinct archival-ink status palettes (`PENDING`, `SUBMITTED`, `IN PROGRESS`, `RESOLVED`, `CLOSED`) and four priority tiers (`Low`, `Medium`, `High`, `Urgent`), every pair verified ≥ 6.2:1 contrast.
- Flat, tactile components with crisp 1px borders, warm ambient shadows, and zero glossy button gradients or rainbow card stripes.

## Colors

Every foreground/background pair below is mathematically verified to pass WCAG 2.1 AA (≥ 4.5:1 for text and badges, ≥ 3.0:1 for form control borders).

### Surfaces & Neutrals
- **Archival Paper** (`#F7F5F0`): Primary page canvas background; reduces glare versus stark `#FFFFFF` or cold `#F8FAFC`.
- **Ledger Sheet** (`#FFFFFF`): Elevated cards, forms, modals, tables, and ticket detail panels.
- **Folio Tint** (`#EDEAE2`): Subtle inset wells, secondary hover states, quoted remarks, and inactive tabs.
- **Table Well** (`#F2EFE9`): Sticky table header rows and subtle filter bars.
- **Hairline Rule** (`#D8D3C8`): Default 1px structural border around cards, dividers, and containers.
- **Fine Rule** (`#E8E4DA`): Inner table row separators and secondary internal dividers.
- **Input Rule** (`#858074`): Interactive border for inputs, selects, and textareas (3.61:1 against `#F7F5F0`).
- **Registrar Ink** (`#1B2420`): Primary body text and headings (14.6:1 on canvas, 15.9:1 on white).
- **Archive Slate** (`#4A5650`): Secondary prose, descriptions, and metadata (7.0:1 on canvas, 7.7:1 on white).
- **Caption Moss** (`#5F6B64`): Muted labels, timestamps, and placeholders (5.1:1 on canvas, 5.6:1 on white, 4.6:1 on `#EDEAE2`).

### Primary — Library Pine
- **Library Pine** (`#17332C`): Primary buttons, key brand anchor, stat total accent (13.6:1 white text contrast).
- **Library Pine Deep** (`#0F241F`): Hover/active press state for primary controls (16.3:1 white text contrast).
- **Library Pine Link** (`#1E5245`): Text links and inline interactive anchors (8.9:1 on white, 8.2:1 on canvas).
- **Library Pine Soft** (`#E2ECE8`): Soft tint for user avatar rings, active chips, and subtle focus halos.
- **Sidebar Pine** (`#132924`): Dark persistent left rail background for Student and Admin workspaces.
- **Sidebar Pine Hover** (`#1C3B33`): Navigation row hover state inside the dark sidebar.
- **Sidebar Pine Active** (`#21443B`): Active route fill paired with `#F4EFE6` Parchment text (9.4:1).
- **Sidebar Ink** (`#C2D0CA` default, `#95ABA2` section labels, `#F4EFE6` active): All ≥ 6.3:1 against `#132924`.

### Secondary — Burnished Terracotta
- **Burnished Terracotta** (`#A64B2A`): Accent action buttons (e.g., primary secondary-emphasis actions like "Send Response"), unread alert indicators, and sparing editorial highlights (5.74:1 white text contrast).
- **Burnished Terracotta Deep** (`#8B3D21`): Hover/active press state (7.53:1 white text contrast).
- **Burnished Terracotta Ink** (`#933F21`): Accessible terracotta text on light surfaces (6.48:1 on canvas).
- **Burnished Terracotta Soft** (`#F7E9E2`): Warm highlight wash paired with `#82361C` text (7.10:1).

### Semantic Statuses (Exact Database Lifecycle)
Each status from `CollegeComplaintSystemJava/database/schema.sql` carries its own unmistakable hue, ink, border, and dot accent — never conflating `PENDING` with `SUBMITTED` or `RESOLVED` with `CLOSED`:

| Status | Background | Text Ink | Border | Accent / Dot | Contrast |
|---|---|---|---|---|---|
| `PENDING` | `#FBF0D9` (Parchment) | `#7C4A0A` (Ochre Ink) | `#E8CFA0` | `#A86A12` | 6.54:1 |
| `SUBMITTED` | `#E2EFF6` (Mist) | `#1E4D6B` (Steel Ink) | `#BDD6E5` | `#2D6F96` | 7.69:1 |
| `IN PROGRESS` | `#F3E8F0` (Vellum) | `#6E3A63` (Mulberry Ink) | `#DDC2D6` | `#8E4D80` | 7.19:1 |
| `RESOLVED` | `#DFEFE7` (Sage) | `#1A563E` (Verdigris Pine) | `#B4D6C5` | `#217353` | 7.22:1 |
| `CLOSED` | `#E9ECE9` (Linen) | `#49524D` (Charcoal Stone) | `#CBD2CD` | `#636E68` | 6.79:1 |
| Error / Destructive | `#F9E5E3` (Blush) | `#8E2620` (Oxblood Ink) | `#E5BCB8` | `#8E2620` | 7.08:1 |

### Semantic Priorities (Exact Database Levels)
Priority tags remain visually distinct from rounded status pills by using a tighter `3px`–`4px` corner radius, optional leading dot/bar glyph inside the tag, and muted archival ink tones:

| Priority | Background | Text Ink | Border | Contrast |
|---|---|---|---|---|
| `Low` | `#ECEEEB` | `#4A5650` | `#D2D6D0` | 6.57:1 |
| `Medium` | `#E3EFF6` | `#214F6E` | `#BFD6E6` | 7.45:1 |
| `High` | `#FCE9DC` | `#8F3D13` | `#ECC3A6` | 6.27:1 |
| `Urgent` | `#FBE4E5` | `#8B1E24` | `#E8B8BA` | 7.51:1 |

### Dashboard Stat Accent Mapping
- **Total Complaints:** `#17332C` (Library Pine)
- **Pending Review:** `#A86A12` (Ochre Amber)
- **In Progress:** `#8E4D80` (Mulberry Plum)
- **Resolved:** `#217353` (Verdigris Pine)

### Named Rules
**The Two-Tone Authority Rule.** Use Library Pine for structure and primary commitments, and reserve Burnished Terracotta for at most one high-signal accent or response action per view. Never place pine, terracotta, and multiple status hues side by side as competing decorative blocks.

**The Ink-On-Tint Rule.** Every badge, alert banner, and status tag pairs a dark saturated ink with a low-saturation warm tint and a matching 1px border — never bright pure fills with white text for status pills, and never unbordered neon pastels.

**The No-Gradient Chrome Rule.** Surfaces, buttons, badges, and headlines stay flat and solid. Contrast, weight, border definition, and warm spacing create hierarchy — never vertical glossy button gradients or gradient-clipped text.

## Typography

**Display & Heading Font:** `Crimson Pro` (variable `400..700`, Georgia fallback) — brings scholarly permanence and civic gravitas to page titles, auth headings, hero statements, and section headers without feeling dusty or ornate.

**Body & UI Font:** `Atkinson Hyperlegible Next` (variable `400..700`, with `Atkinson Hyperlegible` and system sans fallback) — purpose-built by the Braille Institute for distinct character recognition (`1`, `l`, `I`, `0`, `O`), maximizing legibility across forms, tables, complaint descriptions, and mobile screens.

**Identifier & Timestamp Mono:** `JetBrains Mono` (`400..600`, `font-variant-numeric: tabular-nums`) — reserved strictly for sequential ticket IDs (`CMP-00042`), audit timestamps, HTTP/role references, and numeric KPIs inside tables. Never use monospace as a decorative label font.

### Hierarchy
- **Display** (`Crimson Pro`, 600, `2.75rem` / `44px`, line-height `1.12`, tracking `-0.02em`): Public landing hero headline only (clamped smoothly to `2rem` on narrow mobile).
- **Headline** (`Crimson Pro`, 600, `2rem` / `32px`, line-height `1.18`, tracking `-0.015em`): Public section titles and auth page title.
- **Title** (`Crimson Pro`, 600, `1.5rem` / `24px`, line-height `1.25`, tracking `-0.01em`): Authenticated workspace page titles (Dashboard, Complaints, Ticket Details).
- **Card Title** (`Atkinson Hyperlegible Next`, 600, `1.0625rem` / `17px`, line-height `1.35`, tracking `-0.005em`): Section card headings, modal titles, and complaint subject lines.
- **Body** (`Atkinson Hyperlegible Next`, 400, `1rem` / `16px`, line-height `1.55`, measure `65–75ch`): Narrative copy, ticket descriptions, and timeline remarks.
- **Body Small** (`Atkinson Hyperlegible Next`, 400, `0.875rem` / `14px`, line-height `1.5`): Table cells, form values, secondary helper text, and navigation links.
- **Label** (`Atkinson Hyperlegible Next`, 600, `0.75rem` / `12px`, line-height `1.2`, tracking `0.06em`, uppercase): Table column headers, form labels, and stat card titles. Minimum rendered size across the app is `11px`–`12px` for badge labels only.
- **Mono ID** (`JetBrains Mono`, 500, `0.8125rem` / `13px`, line-height `1.4`, `tabular-nums`): Ticket IDs (`CMP-00001`), dates, and aligned counts.

**The Single Serif Voice Rule.** Reserve `Crimson Pro` for headings at `20px` and above (`h1`, `h2`, hero statements, and brand wordmark). Keep all controls, form labels, buttons, table cells, navigation items, and badges in `Atkinson Hyperlegible Next` so interactive chrome stays fast to scan.

## Layout

- **Spacing Scale (4px base unit):** `4px` (`--space-1`), `8px` (`--space-2`), `12px` (`--space-3`), `16px` (`--space-4`), `20px` (`--space-5`), `24px` (`--space-6`), `32px` (`--space-8`), `40px` (`--space-10`), `48px` (`--space-12`), `64px` (`--space-16`), `80px` (`--space-20`).
- **Workspace Shell (Operate mode):** Fixed `252px` left Library Pine sidebar (`#132924`) on desktop, fluid content wrapper with `36px` horizontal padding (`24px` tablet, `16px` mobile), and maximum content width of `1320px` for comfortable reading on ultrawide monitors.
- **Public & Auth Shell:** `1200px` max container with `24px` desktop gutter (`16px` mobile); login card centered at `max-width: 440px`.
- **Responsive Breakpoints:**
  - `1024px`: Two-column stat grids, stacked ticket details sidebar.
  - `768px`: Off-canvas slide-in sidebar drawer (`280px` max `82vw`), stacked filter bar, horizontally scrollable tables.
  - `540px`: Single-column stat cards, full-width primary form actions.
  - `480px`: Compact top header, avatar-only profile capsule, tightened padding (`12px`–`16px`).
- **Touch & Density Discipline:** Minimum `44px` height on primary interactive targets (buttons, inputs, mobile drawer toggles, nav rows) with at least `8px` gap between adjacent actions.

## Elevation & Depth

Complaint Desk is a **tonal, hairline-bordered system** inspired by stacked paper sheets rather than floating glass cards. Shadows stay subtle, warm-tinted (`rgba(23, 36, 32, ...)` — derived from Registrar Ink, never pure black or colored glows), and always carry a vertical offset.

### Shadow Vocabulary
- `--shadow-none`: `none` — default for flat rows, badges, and inline tags.
- `--shadow-sm`: `0 1px 2px rgba(27, 36, 32, 0.05)` — subtle lift on buttons, secondary controls, and list items.
- `--shadow-card`: `0 1px 3px rgba(27, 36, 32, 0.05), 0 1px 2px -1px rgba(27, 36, 32, 0.04)` — ledger sheets, auth card, and dashboard section cards.
- `--shadow-hover`: `0 6px 14px -4px rgba(27, 36, 32, 0.09), 0 2px 4px -2px rgba(27, 36, 32, 0.05)` — interactive cards on hover/focus.
- `--shadow-overlay`: `0 18px 36px -10px rgba(19, 41, 36, 0.18), 0 6px 14px -4px rgba(19, 41, 36, 0.08)` — mobile drawer, popovers, and landing hero ticket preview.

**The Warm Ink Shadow Rule.** Every shadow derives its tint from Registrar Ink (`#1B2420`) or Sidebar Pine (`#132924`) at low opacity. Zero-offset colored halos (e.g., green or purple button glows) are banned.

## Shapes

- **Corner Radius Vocabulary:**
  - `--radius-xs` (`3px`): Priority chips (`Low`, `Medium`, `High`, `Urgent`) and inline ticket ID tags — sharp, archival stamp geometry.
  - `--radius-sm` (`6px`): Buttons, inputs, selects, textareas, sidebar nav rows, table wrappers, and alert banners.
  - `--radius-md` (`10px`): Standard cards, stat boxes, auth card, and section containers.
  - `--radius-lg` (`14px`): Hero mockup frame and major standalone panels.
  - `--radius-pill` (`9999px`): Lifecycle status badges (`PENDING`, `SUBMITTED`, `IN PROGRESS`, `RESOLVED`, `CLOSED`), avatars, and notification counter dots.
- **Border Rule:** Default cards carry a crisp `1px solid #D8D3C8` full perimeter border. Do **not** use thick 4px left-side color stripes on rounded boxes or cards; denote unread/active state with a subtle background tint, leading dot indicator, and clear text label instead.

## Components

Core primitives defined in `CollegeComplaintSystemJava/css/style.css` (and ready for page migrations):

- **Buttons (`.btn`, `44px` height, `6px` radius, `0 20px` padding, `Atkinson Hyperlegible Next` 600, `14px`):**
  - **Primary (`.btn-primary`):** Solid Library Pine (`#17332C`) with white ink, `1px solid #0F241F` border, warm `--shadow-sm`. Hover shifts to `#0F241F` with subtle `translateY(-1px)`. Active scales to `0.985` with zero lift. Disabled uses `0.55` opacity and `not-allowed` cursor.
  - **Accent (`.btn-accent`, aliased from `.btn-blue`):** Solid Burnished Terracotta (`#A64B2A`) with white ink for secondary high-emphasis actions (e.g., sending an admin response). Hover shifts to `#8B3D21`.
  - **Secondary (`.btn-secondary`):** Ledger Sheet (`#FFFFFF`) fill, `1px solid #858074` border, `#1B2420` ink. Hover tints to Folio Tint (`#EDEAE2`) with `#17332C` border.
  - **Ghost (`.btn-ghost`):** Transparent fill, `#1E5245` text. Hover tints to `#E2ECE8`.
  - **Danger (`.btn-danger`):** Blush tint (`#F9E5E3`), `#8E2620` ink, `1px solid #E5BCB8` border. Hover deepens border/fill for destructive confirmation (e.g., deleting a complaint).
- **Focus Ring (`:focus-visible`):** `2px solid #17332C` outline with `2px` offset (and `3px` soft pine halo `#E2ECE8` on inputs), visible against both archival paper and white surfaces. Inside dark sidebar elements, focus ring uses `#F4EFE6`.
- **Status Badges (planned migration in `dashboard.css`):** Full pill (`9999px`), `11px` uppercase `600`, `0.05em` tracking, `3px 10px` padding, `1px solid` matching status border, optional 6px leading dot for non-color reinforcement.
- **Priority Tags (planned migration in `dashboard.css`):** Crisp `3px` radius chip, `11px` uppercase `700`, `2px 8px` padding, `1px solid` matching priority border — visually distinct from status pills so both can sit side by side cleanly.
- **Inputs & Controls:** `44px` height, `1px solid #858074`, `#FFFFFF` fill, `#1B2420` text, `#5F6B64` placeholder, `10px 14px` padding, `6px` radius. Focus transitions border to `#17332C` with `box-shadow: 0 0 0 3px #E2ECE8`.
- **Browser Surfaces:** Branded `::selection` (`#E2ECE8` background / `#17332C` text), `caret-color: #17332C`, subtle custom warm scrollbar thumbs (`#D8D3C8` resting / `#858074` hover), `text-underline-offset: 3px`, and `font-variant-numeric: tabular-nums` on numeric cells and KPI values.

### Motion & Interaction
- **Easing:** `--ease-out: cubic-bezier(0.22, 1, 0.36, 1)` (exponential settle, zero rubbery bounce) and `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`.
- **Durations:**
  - `--duration-fast: 140ms` — micro hover, focus ring, button press.
  - `--duration-base: 220ms` — dropdowns, tab shifts, subtle card lifts, row reveals.
  - `--duration-slow: 320ms` — mobile sidebar drawer slide and backdrop fade.
- **Rules:**
  - Animate only `transform`, `opacity`, `background-color`, `border-color`, `color`, and `box-shadow` (never `width`, `height`, or layout-thrashing properties).
  - Reserve entrance motion to one calm reveal per surface (no identical staggered fades on every card across dashboards).
  - Honor `@media (prefers-reduced-motion: reduce)` globally by collapsing animations and transitions to `0.01ms` and disabling smooth scrolling.

## Do's and Don'ts

### Do:
- **Do** use semantic CSS tokens (`--surface-canvas`, `--brand-primary`, `--status-resolved-bg`, `--priority-urgent-ink`) instead of hardcoded hex values.
- **Do** keep `Crimson Pro` for headings ≥ `20px`, `Atkinson Hyperlegible Next` for all UI/body text, and `JetBrains Mono` (`tabular-nums`) for ticket IDs and timestamps.
- **Do** distinguish every status (`PENDING`, `SUBMITTED`, `IN PROGRESS`, `RESOLVED`, `CLOSED`) and every priority (`Low`, `Medium`, `High`, `Urgent`) with its own text label, background tint, dark ink, and 1px border.
- **Do** maintain a minimum `44px` height on interactive buttons, inputs, and mobile navigation targets with visible `:focus-visible` outlines.
- **Do** pair `font-variant-numeric: tabular-nums` with all dashboard counts, ticket IDs, and date columns so numbers align vertically.
- **Do** keep all shadows tinted with Registrar Ink (`#1B2420`) or Sidebar Pine (`#132924`) at low opacity with a vertical offset.

### Don't:
- **Don't** introduce purple-blue AI gradients, neon emerald buttons, or raw Tailwind slate/indigo defaults (`#0f172a`, `#3b82f6`, `#8b5cf6`, `#10b981`).
- **Don't** use vertical glossy gradients on buttons or gradient-clipped text on headlines.
- **Don't** style `RESOLVED` or `CLOSED` tickets in orange or reuse the same pill colors for `PENDING` and `SUBMITTED`.
- **Don't** add thick colored left-border stripes to rounded notification items or rainbow top bars on stat cards during page redesigns; use full 1px borders, subtle tint shifts, and crisp leading indicators/labels.
- **Don't** drop body or secondary text contrast below 4.5:1 (or below 3.0:1 on form borders and large display text), or ship emoji as UI icons.
- **Don't** animate layout properties (`width`, `height`, `top`, `left`) or ignore `prefers-reduced-motion`.
