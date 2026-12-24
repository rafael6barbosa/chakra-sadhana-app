---
name: Chakra Sadhana
description: Prática contemplativa de chakras com áudio e acompanhamento diário.
colors:
  app-dark: "#151718"
  surface-dark: "#1c2021"
  card-dark: "#222728"
  card-alt-dark: "#2b3031"
  text-primary-dark: "#f3f0e9"
  text-secondary-dark: "#c1bdb5"
  text-muted-dark: "#9c9992"
  accent-dark: "#df786b"
  app-light: "#f1eee8"
  surface-light: "#f8f6f1"
  card-light: "#fffdf9"
  text-primary-light: "#292622"
  accent-light: "#b64e43"
  chakra-root: "#df786b"
  chakra-sacral: "#e59a5d"
  chakra-solar: "#d9bd61"
  chakra-heart: "#70ad85"
  chakra-throat: "#62a7b6"
  chakra-third-eye: "#887ac7"
  chakra-crown: "#b57fba"
typography:
  body:
    fontFamily: "Figtree, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  title:
    fontFamily: "Figtree, Segoe UI, sans-serif"
    fontSize: "1.12rem"
    fontWeight: 700
    letterSpacing: "-0.025em"
  display:
    fontFamily: "Figtree, Segoe UI, sans-serif"
    fontSize: "clamp(1.8rem, 3vw, 2.3rem)"
    fontWeight: 700
    lineHeight: 1.14
    letterSpacing: "-0.04em"
rounded:
  sm: "9px"
  md: "14px"
  lg: "20px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "16px"
  lg: "24px"
components:
  button:
    backgroundColor: "{colors.card-dark}"
    textColor: "{colors.text-primary-dark}"
    rounded: "{rounded.sm}"
    height: "42px"
    padding: "9px 14px"
  button-primary:
    backgroundColor: "{colors.accent-dark}"
    textColor: "#201918"
    rounded: "{rounded.sm}"
    height: "42px"
    padding: "9px 14px"
  card:
    backgroundColor: "{colors.card-dark}"
    textColor: "{colors.text-primary-dark}"
    rounded: "{rounded.lg}"
    padding: "clamp(18px, 2.5vw, 26px)"
  chip:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.text-secondary-dark}"
    rounded: "{rounded.pill}"
    padding: "5px 10px"
---

# Design System: Chakra Sadhana

## Overview

**Creative North Star: "Santuário cotidiano"**

Chakra Sadhana is a quiet, welcoming space for choosing a chakra practice, starting a guided or frequency meditation, and returning to personal progress. Warm graphite surfaces and soft terracotta create a grounded base; the selected chakra supplies a distinct semantic hue without replacing readable names or labels.

The light theme carries the same warm material character into daytime use. The interface favors clear task hierarchy, generous touch targets, and restrained depth over decorative glass, gamified dashboards, or noisy gradients.

**Key Characteristics:**
- Warm, near-black graphite and soft ivory surfaces.
- A restrained terracotta action color with seven semantic chakra hues.
- Figtree typography, softly rounded controls, and quiet tonal layering.
- Responsive navigation and an immersive but functional meditation player.

## Colors

The palette pairs warm graphite and ivory neutrals with a terracotta action accent; chakra colors identify the active practice.

### Primary
- **Terracotta (dark)** (#df786b): primary action and focused chakra state on the default dark theme.
- **Terracotta (light)** (#b64e43): primary action and focus on the light theme.

### Secondary
- **Root coral** (#df786b), **sacral amber** (#e59a5d), and **solar sand** (#d9bd61): semantic chakra accents.
- **Heart green** (#70ad85), **throat teal** (#62a7b6), **third-eye indigo** (#887ac7), and **crown mauve** (#b57fba): semantic chakra accents.

### Neutral
- **Graphite** (#151718), **raised graphite** (#1c2021), and **card charcoal** (#222728): dark-theme page, secondary surface, and card layers.
- **Warm ivory** (#f1eee8), **paper** (#f8f6f1), and **soft white** (#fffdf9): corresponding light-theme layers.
- **Warm white** (#f3f0e9) and **ink** (#292622): primary text in dark and light themes.

### Named Rules

**The Chakra Names Stay Legible Rule.** Chakra hues may identify selection and audio focus, but names, frequency, and state remain visible as text.

## Typography

**Display / Body Fonts:** Figtree is served locally, with Segoe UI and sans-serif fallbacks. Its friendly, compact forms support a calm interface without sacrificing clarity.

### Hierarchy
- **Display** (700, `clamp(1.8rem, 3vw, 2.3rem)`, 1.14 line-height, -0.04em tracking): home greeting and page lead.
- **Title** (700, 1.12rem, -0.025em tracking): brand and prominent section headings.
- **Body** (400, 16px, 1.55 line-height): reading copy, labels, and controls.
- **Label** (600–700, 0.7–0.88rem): metadata, status chips, and compact actions.
- **Timer** (600, `clamp(2.6rem, 7vw, 3.45rem)`, tabular numerals): remaining session time.

## Layout

The app uses a centered shell capped at 1240px. A sticky header and horizontal navigation lead into a spacious main region; the home practice and supporting content use responsive grids that collapse to a single column at 900px. At 680px and below, the navigation becomes fixed to the bottom for thumb reach. Compact rules apply at 600px and 390px.

Main content uses 30px top padding, a responsive 18–36px horizontal inset, and 42px below. The base spacing rhythm is 6, 10, 16, and 24px; cards use responsive padding rather than a single rigid density.

## Elevation & Depth

Depth comes primarily from warm tonal layers and subtle borders. Cards use a soft 12px/32px shadow; the meditation modal receives a deeper 24px/64px separation shadow, while chakra-colored glow is reserved for the breathing visual.

**Shadow Vocabulary:** `0 12px 32px rgba(0, 0, 0, 0.14)` for cards; `0 24px 64px rgba(0, 0, 0, 0.3)` for the modal; `0 8px 28px` chakra-tinted glow for the breathing orb.

## Shapes

Controls use 9px corners, standard surfaces use 14px, and cards/modal surfaces use 20–22px. Pills mark compact categories and states; circular forms belong to the breathing visual. A subtle full border defines surfaces without heavy outlines.

## Components

### Buttons
Compact, high-contrast controls use a 42px minimum height, 9px 14px padding, and 9px corners. Secondary actions sit on card surfaces; the primary action uses the selected chakra accent. Hover changes surface/border, active presses slightly, and keyboard focus uses a visible 2px ring.

### Cards
Content cards use a warm dark or light surface, 1px subtle border, 20px corners, responsive 18–26px padding, and a soft shadow. Layout and typography—not decorative accent bars—separate card content.

### Chips
Compact pill labels use a surface tint and subtle border. Active, awakened, and blocked states combine color with explicit text.

### Navigation
The desktop navigation is a translucent horizontal strip below the sticky header. On narrow screens it anchors to the bottom edge; active navigation uses the warm accent tint and retains its label beside the icon.

### Meditation Player
The protected modal is capped at 860px and pairs a chakra-colored breathing visual with a control column; below 900px it stacks. A tabular countdown, explicit progress bar, pause/resume, restart, finish, and close controls keep the session state clear.

## Do's and Don'ts

### Do:
- **Do** use the warm graphite/ivory surfaces and terracotta accent defined above.
- **Do** keep chakra names and session states readable without relying on color alone.
- **Do** preserve the responsive 1240px shell and bottom navigation on mobile.
- **Do** retain visible keyboard focus and reduced-motion behavior.

### Don't:
- **Don't** force interface copy into uppercase.
- **Don't** use chakra hues as decoration unrelated to selection or practice.
- **Don't** turn the home screen into a gamified metrics dashboard.
- **Don't** use glass or glow as decoration outside the modal and breathing visual.
