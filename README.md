# marthings.github.io

Portfolio site

## Lägga till ett projekt

Skapa en Markdown-fil i `_projects/`. Filnamnet blir URL:en: `_projects/nokkit.md` publiceras som `/case/nokkit/` (och `/case/nokkit` utan avslutande snedstreck fungerar på GitHub Pages).

```yaml
---
title: NOK-kit
summary: Ett enhetligt designsystem för Natur & Kulturs digitala tjänster.
role: UX, UI, Facilitator
year: 2024
stack:
  - Figma
  - Design tokens
live_url:
repo_url:
cover: /assets/images/designsystem-tokens.jpg
cover_alt: Nok kit designsystem
color: case-purple
tags:
  - designsystem
order: 1
status: publicerad
kind: jobb
---

Kort beskrivning och bilder i Markdown. HTML går bra när layouten behöver exakta klasser.
```

- `kind: jobb` listas på startsidan. `kind: eget` listas på `/projekt/`.
- `status: publicerad` ger länken "Spana in". `status: snart` ger texten "Mer kommer snart" utan länk.
- `color` ska vara en befintlig case-färg, till exempel `case-purple`, `case-blue`, `case-teal`, `case-orange`, `case-yellow`, `case-pink` eller `case-green`.
- `order` styr sorteringen inom samma `kind`.
- Valfritt `heading` och `intro` används på detailsidan om de skiljer sig från `title` och `summary`.
