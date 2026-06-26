---
version: alpha
name: design4pro
description: >-
  Visual design system for the design4pro (hydrogen-remix) storefront.
  This is a neutral BASELINE describing the current unstyled Hydrogen
  skeleton. The definitive identity — mirroring carhartt-wip.com — is
  established in D4PRO-63 and will replace these tokens.
colors:
  primary: "#1A1A1A"
  secondary: "#6C7278"
  background: "#FFFFFF"
  surface: "#FFFFFF"
typography:
  heading:
    fontFamily: system-ui
    fontSize: 2rem
    fontWeight: "700"
    lineHeight: "1.2"
  body:
    fontFamily: system-ui
    fontSize: 1rem
    fontWeight: "400"
    lineHeight: "1.5"
  label-caps:
    fontFamily: system-ui
    fontSize: 0.75rem
    fontWeight: "600"
    letterSpacing: 0.05em
rounded:
  none: 0px
  sm: 4px
  md: 8px
spacing:
  none: 0
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    typography: "{typography.label-caps}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  button-primary-hover:
    backgroundColor: "{colors.secondary}"
    textColor: "#FFFFFF"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
  caption:
    textColor: "{colors.secondary}"
    typography: "{typography.body}"
---

## Overview

**Status: baseline scaffold.** These tokens describe the *current* state of the
storefront — the unstyled Hydrogen skeleton rendered with the browser's default
system font and high-contrast black-on-white. They exist so agents have a valid,
concrete starting point rather than guessing.

The real design language (typography pairing, color palette, spacing rhythm, radius)
is defined in [D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63/clone-httpswwwcarhartt-w-ipcom)
after auditing [carhartt-wip.com](https://www.carhartt-wip.com/), and will overwrite
every value here. Treat the tokens below as placeholders, not decisions.

This file follows the [google-labs-code/design.md](https://github.com/google-labs-code/design.md)
format. Validate with `npx @google/design.md lint DESIGN.md`.

## Colors

A minimal high-contrast neutral palette. There is intentionally no accent color yet —
interaction affordances currently reuse `primary`. A dedicated accent (and supporting
on-colors, borders, states) arrives with the Carhartt WIP system.

- **Primary (#1A1A1A):** Deep ink for headings, body text, and primary buttons.
- **Secondary (#6C7278):** Slate for captions, metadata, and the hover state.
- **Background (#FFFFFF):** Page canvas.
- **Surface (#FFFFFF):** Cards and elevated containers (currently equal to background).

## Typography

All roles use the OS `system-ui` stack — no web font is loaded today. The final system
will select a display/heading face and a text/body face (Carhartt WIP uses a
workwear-style sans; the choice is part of D4PRO-63).

- **heading:** 2rem / 700 / 1.2 — page and section titles.
- **body:** 1rem / 400 / 1.5 — running text and UI labels.
- **label-caps:** 0.75rem / 600 / +0.05em tracking — small uppercase UI labels (buttons,
  eyebrows). Uppercase is applied in CSS; only the metrics live in the token.

## Layout

Spacing is a 4px-based scale. It governs component padding and stack/gap rhythm until a
formal layout grid is introduced.

- **none → xl:** 0, 4px, 8px, 16px, 24px, 32px.
- Default content width, breakpoints, and grid columns are not yet defined (D4PRO-63).

## Shapes

Border radius is intentionally restrained — the skeleton is essentially square.

- **none: 0px** — images, dividers.
- **sm: 4px** — buttons, cards, inputs.
- **md: 8px** — larger surfaces (reserved; little current use).

## Components

Only the structural primitives needed by the skeleton are modeled. Full component
coverage (nav, product card, cart drawer, forms, etc.) is part of the Carhartt WIP build.

- **page** — the document canvas (background + primary text).
- **button-primary** / **button-primary-hover** — solid primary button; hover shifts to
  secondary slate.
- **card** — generic surface container (collection/product tiles later).
- **caption** — secondary-text metadata.

## Do's and Don'ts

- **Do** replace every token here with the audited Carhartt WIP values in D4PRO-63.
- **Do** keep `npx @google/design.md lint DESIGN.md` clean (no broken token references).
- **Do** add component variants as separate entries (e.g. `button-primary-active`).
- **Don't** put system architecture or working rules in this file — those live in
  `ARCHITECTURE.md` and `CLAUDE.md` respectively.
- **Don't** invent brand colors/fonts ahead of the D4PRO-63 audit.
