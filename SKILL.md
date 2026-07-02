---
name: ipa-day-sp-design
description: Use this skill to generate well-branded interfaces, posts, stories, posters and assets for the IPA Day São Paulo craft-beer festival — production or throwaway prototypes/mocks. Contains the brand's colors, type, fonts, logo, grafismos and reusable components.
user-invocable: true
---

# IPA Day SP — Design System

Read `readme.md` first for the full guide, then explore the other files.

**The brand in one line:** cerveja, música e lúpulo numa estética urbana, crua e irreverente — graffiti, pincelada de tinta, parede raspada e neon de balada. Punk de rua encontra festival craft. Fundo SEMPRE escuro.

## Two visual modes
1. **Punk / grunge poster** (dominant) — black scratched wall, brush headline (white + red), hand-drawn marks (crown, star, X, dead-smiley, arrows), torn photo cutouts.
2. **Festival / neon** (logo + KV + ticket promo) — black base, saturated neon (rosa/ciano/amarelo/roxo), graffiti drips, glow.

## Where things live
- `styles.css` — link this one file to get all tokens + fonts.
- `tokens/` — colors, typography, spacing, textures (CSS custom properties + utility classes like `.bg-concrete`, `.tex-grain`, `.hl-brush`, `.neon-rosa`).
- `assets/` — logo, KV, 6 real reference posters.
- `guidelines/` — specimen cards (colors, type, spacing, grafismos, modes).
- `components/` — React primitives: `Button`, `Tag` (core); `Grafismo`, `BrushHeadline`, `InfoPill`, `PosterFrame` (brand).
- `templates/` — ready editable pieces: `post-feed.html` (1080²), `story-ingresso.html` (1080×1920).

## How to use
- **Visual artifacts** (posts, stories, mocks): copy assets out and produce static HTML. Start from a file in `templates/` or compose `PosterFrame` + `BrushHeadline` + `Grafismo` + `InfoPill`.
- **Production code**: link `styles.css`, use the CSS custom properties and components.
- If invoked with no guidance, ask what to build (post? story? poster? line-up?), which mode (punk vs festival), and the copy/data — then act as an expert designer outputting HTML or production code.

## Hard rules
- Never use a white/light background. Never use OS emoji — use `Grafismo` marks instead.
- Headlines are big and in caps/brush; one word per line, each line its own color.
- Tom de voz: PT-BR de rua, direto, provocativo, "você". CRU · AUTÊNTICO · SEM FRESCURA.
