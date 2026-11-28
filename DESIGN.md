---
name: Kinetic Blueprint
colors:
  surface: '#0a122a'
  surface-dim: '#0a122a'
  surface-bright: '#313852'
  surface-container-lowest: '#050d25'
  surface-container-low: '#131a33'
  surface-container: '#171e37'
  surface-container-high: '#212942'
  surface-container-highest: '#2c344d'
  on-surface: '#dbe1ff'
  on-surface-variant: '#c3c6d7'
  inverse-surface: '#dbe1ff'
  inverse-on-surface: '#282f49'
  outline: '#8d90a0'
  outline-variant: '#434655'
  surface-tint: '#b4c5ff'
  primary: '#b4c5ff'
  on-primary: '#002a78'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#0053db'
  secondary: '#7bd0ff'
  on-secondary: '#00354a'
  secondary-container: '#00a6e0'
  on-secondary-container: '#00374d'
  tertiary: '#4edea3'
  on-tertiary: '#003824'
  tertiary-container: '#007d55'
  on-tertiary-container: '#bdffdb'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#0a122a'
  on-background: '#dbe1ff'
  surface-variant: '#2c344d'
typography:
  display-hero:
    fontFamily: Space Grotesk
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.03em
  display-hero-mobile:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 26px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-badge:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2.5rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system expresses the precision, ambition, and architectural clarity of an emerging software engineer and web technologist. It balances institutional academic discipline with cutting-edge engineering capability. The interface must feel deliberately engineered, highly functional, and visually electric—resembling a high-end IDE meets modern developer platform.

The aesthetic bridges **Modern Technical Minimalism** with **Subtle Glassmorphism**:
- Structural layouts anchored by crisp geometric planes and sharp visual hierarchy.
- Translucent, frosted glass cards with gossamer border treatments that catch ambient light.
- Micro-details borrowed from developer tooling: monospace status indicators, semantic badges, and crisp interactive states.
- High visual tension between cavernous deep navies and searing electric royal blue accents, evoking code running smoothly in high-contrast execution environments.

## Colors

The palette operates in a native dark mode to emphasize code readability, complex architectural diagrams, and interactive project demos, supported by high-clarity surface roles.

### Color Hierarchy & Roles
- **Primary (`#2563EB`)**: Electric Royal Blue. Used for core call-to-actions, terminal active states, key graph nodes, and interactive highlights.
- **Secondary (`#38BDF8`)**: Radiant Cyan/Sky. Used for focus states, glow accents, active tab borders, and live link interactions.
- **Tertiary (`#10B981`)**: Terminal Emerald. Reserved for system status indicators, deployment health, git success logs, and live production badges.
- **Neutral (`#0B132B` to `#1C2541`)**: Deep Abyss Navy. Forms the ground substrate and elevated card frames.
- **Canvas Bases**:
  - Root Background: `#0B132B`
  - Elevated Container / Glass Substrate: `rgba(28, 37, 65, 0.65)`
  - Elevated Popover / Modal: `#1C2541`
- **Text & Foreground**:
  - Primary Text: `#F8FAFC` (Slate 50)
  - Secondary / Muted Text: `#94A3B8` (Slate 400)
  - Hairline Border Accent: `rgba(148, 163, 184, 0.12)`

## Typography

The typographic stack balances engineered precision with frictionless readability across narrative case studies and technical breakdowns.

- **Headlines (`Space Grotesk`)**: Provides an assertive, technical, and slightly idiosyncratic geometry. It conveys architectural solidity without feeling cold or unapproachable.
- **Body (`Geist`)**: Delivers hyper-clean neutral legibility optimized specifically for technical writing, documentation, and structural UI elements.
- **Labels & Microcopy (`JetBrains Mono`)**: Powers metadata badges, git tags, stack lists, line numbers, and metric counters. It grounds the aesthetic firmly in modern software engineering culture.

### Typographic Hierarchy Rules
- Never use monospace styling for long-form narrative text; reserve it strictly for badges, code blocks, metrics, and timestamps.
- Apply negative letter tracking (`-0.02em` to `-0.03em`) to all large headings to maintain optical density on high-density displays.

## Layout & Spacing

The layout is built upon a **12-column responsive fluid grid** with a maximum content constraint of `1280px`. The grid supports strict technical alignment—showcasing code blocks alongside project renders with identical baseline alignments.

### Grid & Form Factor Breakpoints
- **Desktop (1024px and above)**: 12-column grid, `margin: 2.5rem`, `gutter: 1.5rem`. Layout supports asymmetrical splits (e.g., 5-column project manifesto sticky rail alongside 7-column interactive code execution timeline).
- **Tablet (768px – 1023px)**: 8-column grid, `margin: 2rem`, `gutter: 1.25rem`. Complex dual rails stack into unified vertical sections.
- **Mobile (below 768px)**: 4-column grid, `margin: 1.25rem`, `gutter: 1rem`. Project showcases collapse into unified swipeable or vertically scrolling architectural cards.

### Spacing Rules
- Component interiors strictly leverage the `space-*` scale: `space-xs` (4px) for badge internals, `space-sm` (8px) for tag gaps, `space-md` (16px) for card body padding, `space-lg` (24px) for card headers, and `space-xl` (40px) between stacked sub-modules.

## Elevation & Depth

Visual depth is achieved through **glassmorphic stratification** paired with **electric ambient back-glows**, avoiding heavy opaque drop shadows.

### Elevation Levels
1. **Canvas Substrate (Ground)**: Deep Navy `#0B132B`. Receives fine SVG blueprint dot-grid overlays (`opacity: 0.05`).
2. **Glass Container Tier (Elevation 1)**: Translucent plate `rgba(28, 37, 65, 0.65)` layered with `backdrop-filter: blur(12px)`. Outlined with a top-lit gradient border (`rgba(255, 255, 255, 0.15)` on top fading to `rgba(255, 255, 255, 0.02)` at the bottom).
3. **Floating Interactive Tier (Elevation 2)**: For dropdown menus, command palettes, and project dialogs. Solid `#1C2541` backing with `backdrop-filter: blur(20px)` and an ambient, low-opacity radial shadow: `0 16px 36px -8px rgba(0, 0, 0, 0.6)`.
4. **Accent Beacon Glow**: Focused elements (e.g., active hero terminal or primary action buttons) project an electric blue glow: `0 0 24px -4px rgba(37, 99, 235, 0.35)`.

## Shapes

The interface utilizes a **Soft (Level 1)** shape system. This creates a refined, industrial aesthetic that feels deliberate, technical, and precise, preventing the software portfolio from looking generic or overly rounded.

- **Standard Inputs, Badges, & Buttons**: `0.25rem` (4px) corner radius.
- **Cards, Code Panels, & Viewports**: `rounded-lg` (`0.5rem` / 8px).
- **Modals, Floating Toolbars, & Hero Containers**: `rounded-xl` (`0.75rem` / 12px).
- Strict adherence: Interactive elements maintain subtle bevels and sharp corner contours rather than bulbous capsule shapes.

## Components

### Buttons
- **Primary**: Solid electric royal blue (`#2563EB`) background, high-contrast white text, `font-family: JetBrains Mono`, `rounded: 4px`. Hover state triggers a subtle luminosity shift (`#3B82F6`) and a localized `0 0 16px rgba(37, 99, 235, 0.4)` accent halo.
- **Secondary / Ghost**: Deep navy glass background (`rgba(28, 37, 65, 0.7)`), 1px stroke of `rgba(148, 163, 184, 0.2)`. On hover, border color animates to `#38BDF8` with zero layout shift.
- **Icon / Terminal Triggers**: Monospace square actions (36px × 36px) featuring inline SVG icons with subtle 1px inner borders.

### Badges & Tech Chips
- **Tech Stack Badges**: Compact pills using `label-badge` (`JetBrains Mono`, 11px uppercase). Background: `rgba(37, 99, 235, 0.1)`, text: `#38BDF8`, border: `1px solid rgba(56, 189, 248, 0.25)`.
- **Live Status Indicator**: Green ping dot (`#10B981`) with a radiating pulse animation alongside uppercase monospace copy (`"LIVE DEMO"` or `"API OPERATIONAL"`).

### Cards & Code Viewports
- **Project Case Study Cards**: Dual-zone layout. Top zone contains preview viewport with subtle scanline or wireframe accents; bottom zone houses narrative metrics, stack badges, and git repository actions.
- **Code Snippet Blocks**: Darker recessed frame (`#070B19`), inset 1px border, code syntax highlighted with slate, cyan, and emerald tokens. Header includes three terminal action dots (red, yellow, green) and a quick copy-to-clipboard action.

### Input Fields & Search Bars
- Background: `rgba(11, 19, 43, 0.8)`.
- Border: `1px solid rgba(148, 163, 184, 0.2)`. Focus state overrides border to `#2563EB` paired with an instantaneous outer glow (`0 0 0 3px rgba(37, 99, 235, 0.2)`).

### Command Palette (Specialty Component)
- Keyboard shortcut activated (`Cmd+K`). Floats at Elevation 2 with `backdrop-filter: blur(24px)`. Provides instant fuzzy search across projects, technical documentation, skills graph, and contact channels.