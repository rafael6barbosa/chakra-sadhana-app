---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Chakra Sadhana surface brief

## Scope

Redesign the existing single-file app in `index.html`. Start with Home and the meditation player, then carry one responsive visual system through Chakras and Journey.

## Mode

Operate. The audience is people practicing meditation and chakra-focused well-being. Their job is to choose a chakra and duration, start guided or standard-frequency audio, and return to their locally saved practice history.

## Proof

The interface must expose real chakra names, mantra, frequency, audio mode, timer, progress, and session controls. Existing journaling, diagnosis, rituals, ambient sounds, challenges, backup/restore, theme, language, and local persistence remain available.

## Constraints

Use HTML, CSS, and vanilla JavaScript only. Preserve `chakra_sadhana_v2`, `chakra_sadhana_theme`, and their data formats. Keep seven chakra-specific colors, dark mode, mobile and desktop support, Portuguese copy in sentence case, and explicit labels alongside color. Root defaults to 396 Hz and nine minutes; retain the other chakras, duration choices, and audio modes. No new product claims or backend.

## Direction contract

### THESIS
Chakra Sadhana starts a chakra-specific guided or standard-frequency practice in a few taps and keeps practice history on device; it refuses an activity dashboard as the first task.

### OWN-WORLD
Translate the chosen everyday-consumer app language into a quiet, dark surface: friendly rounded sans, comfortable touch targets, gently rounded controls, and seven semantic chakra hues. The selected chakra supplies the action accent; hue never replaces a readable label. Reserve translucent surfaces for real overlays.

### STORY
The visitor sees today’s focus, confirms chakra, mode, and duration, then starts. The player keeps breath, elapsed state, pause, resume, restart, finish, and close explicit; sessions continue to feed the existing local journey.

### FIRST VIEWPORT
At desktop width, a compact header and familiar navigation lead into a two-column home: today’s practice and controls on the left, the seven named chakra choices on the right. Rituals and weekly practice follow. On mobile, stack the practice first and keep navigation thumb-reachable.

### FORM
Warm consumer-app surface, challenger 4 of the six fresh challengers in reroll 1; `seed:9e13ea412e45c7af`.

### FINISH
"unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

## Open decisions

None. The user chose the warm consumer-app direction and confirmed preserving all chakra and duration choices.
