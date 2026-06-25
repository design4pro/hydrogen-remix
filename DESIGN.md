---
version: alpha
name: Ink & Paper
description: >-
  Starter visual identity for the hydrogen-remix Hydrogen storefront — editorial
  monochrome (ink on warm paper) with a single clay accent reserved for urgency.
  Baseline to be refined with brand/design input; see PLAN.md Phase 2.
colors:
  primary: "#121212"
  on-primary: "#FFFFFF"
  secondary: "#6B7280"
  tertiary: "#B8422E"
  on-tertiary: "#FFFFFF"
  surface: "#FFFFFF"
  background: "#F7F7F5"
typography:
  display:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 2.5rem
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 1.5rem
    fontWeight: 600
    lineHeight: 1.3
  body-lg:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  label-caps:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 0.75rem
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.08em
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    height: 44px
  button-primary-hover:
    backgroundColor: "#000000"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    height: 44px
  button-secondary-hover:
    backgroundColor: "#F2F2F0"
    textColor: "{colors.primary}"
  badge-sale:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    height: 44px
    padding: "8px 12px"
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: 16px
  page:
    backgroundColor: "{colors.background}"
  header:
    backgroundColor: "{colors.surface}"
    height: 64px
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  text-muted:
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
---

# DESIGN.md

Visual identity for the `hydrogen-remix` storefront, following the
[Google `design.md` format](https://github.com/google-labs-code/design.md). The YAML tokens above
are the normative values; the prose below explains _why_ and how to apply them. For architecture
see [CLAUDE.md](./CLAUDE.md); for the roadmap see [PLAN.md](./PLAN.md).

## Overview

**Editorial minimalism for commerce.** Ink on warm paper — a high-end broadsheet or gallery
aesthetic. The interface is almost monochrome so product photography is the hero; a single clay
accent exists only to signal urgency (sale price, low stock, promo). The result reads premium,
stays fast (no web fonts today), and keeps conversion paths obvious.

> This is a **starter baseline** that regularizes the skeleton's existing black/white CSS into a
> proper token system. Replace `name`, the accent, and the type pairing once a brand direction is
> set (PLAN.md, Phase 2).

## Colors

A high-contrast neutral core with one accent. Pure `#000`/`#fff` are softened to reduce harshness
and OLED smear.

- **Primary `#121212`** — ink. Headlines, the dominant CTA, footer background. The structural color of the UI.
- **On-primary `#FFFFFF`** — text and icons placed on primary (buttons, footer).
- **Secondary `#6B7280`** — slate. Captions, metadata, helper text, muted/`text-muted`. Meets WCAG AA on both surface and background.
- **Tertiary `#B8422E`** — "Boston Clay". The **only** accent. Reserved for urgency: sale badges, compare-at-price highlights, stock warnings. Never decorative.
- **On-tertiary `#FFFFFF`** — text on tertiary (5.45:1 on clay — passes AA).
- **Surface `#FFFFFF`** — cards, inputs, header, buttons.
- **Background `#F7F7F5`** — warm paper page foundation, softer than pure white.

Hairline separators use `#E5E5E5` (documented here, not a token, since the component model has no
`border` property — apply directly in CSS as `--color-border`).

## Typography

A **system-ui sans stack** is used everywhere today: zero web-font cost, matches the current build
(no font is loaded), and renders crisply on every platform. When a brand wordmark/typeface is chosen
(PLAN.md Phase 2), swap `fontFamily` on these tokens in one place.

- **display / h1 / h2** — tight tracking (`-0.02em` → `-0.01em`) for confident editorial headlines.
- **body-lg / body-md / body-sm** — generous 1.5–1.6 line-height for readable product copy.
- **label-caps** — small, semibold, wide-tracked uppercase for eyebrows and section labels (e.g. the
  `predictive-search-result h5` headers). Render with `text-transform: uppercase`.

## Layout

Mobile-first, content-max grids. Values mirror the skeleton's CSS variables.

- **Header** is `64px` tall, sticky, surface-colored (`--header-height`).
- **Content grids** use `--grid-item-width: 355px` with `repeat(auto-fit, minmax(355px, 1fr))` for
  product/collection/blog cards; gutters of `16px` (mobile) / `24px` (desktop).
- **Product page** is a single column that becomes `1fr 1fr` (image / detail) at `45em`, with a
  sticky detail pane.
- **Cart/search drawer (`aside`)** is `400px` wide (`--aside-width`), full-height, slides in from the
  right over a dimming overlay.
- **Spacing** is a 4px-based scale (`xs 4 → 2xl 48`); all paddings/gaps derive from it.

## Elevation & Depth

Depth is **restrained**. The interface is flat by default and separates elements with hairline
borders rather than shadows. The only meaningful elevation is the cart/search drawer:

- Drawer: `box-shadow: 0 0 50px rgba(0, 0, 0, 0.3)`.
- Scrim/overlay behind it: `rgba(0, 0, 0, 0.2)`.

Do not add card shadows — use `#E5E5E5` hairline borders instead.

## Shapes

Confidently square-ish with small radii — never pillowy.

- **`sm` 4px** — the workhorse: images, inputs, badges, buttons (matches `img { border-radius: 4px }`).
- **`md` 8px** — cards and larger surfaces.
- **`lg` 12px** — sparingly, for prominent containers.
- **`full` 9999px** — only for product-option swatches (the `1.25rem` color dots in `ProductForm.jsx`).

## Components

Map tokens to the skeleton's existing CSS classes.

- **`button-primary`** — ink fill, white text. The single primary action (Add to cart, Checkout). Hover deepens to pure black. Existing usage: `AddToCartButton`.
- **`button-secondary`** — surface fill, ink text. Secondary actions (Continue shopping, filters). **Always pair with a `#E5E5E5` hairline border** — surface-on-paper has low edge contrast.
- **`badge-sale`** — clay fill, white text, uppercase. Sale / promo tags only.
- **`input`** — surface fill, 44px tall, 4px radius (matches `.order-search-input`).
- **`card`** — surface, 8px radius; product/collection/blog tiles.
- **`page` / `header` / `footer`** — background, surface header (64px), ink footer with light links.
- **`text-muted`** — secondary-colored body-sm for captions and metadata.

## Do's and Don'ts

- **Do** make ink (`primary`) the single CTA color. One clear action per view.
- **Don't** introduce a second accent. Tertiary is reserved for urgency (sale/stock), nothing else.
- **Do** keep all interactive targets ≥ `44px` tall (buttons, inputs, swatches).
- **Don't** use raw `#000` / `#fff` — use `primary` / `surface` tokens so hover and theming stay consistent.
- **Do** give secondary/outline buttons a `#E5E5E5` hairline border on the paper background.
- **Don't** elevate cards with shadows — separate with hairline borders.
- **Do** render deferred/streamed sections (see CLAUDE.md loader pattern) behind a skeleton built from `surface`/`background`, never a blank gap.
- **Don't** bend the type scale — pick a token (`display` → `body-sm`), don't hand-roll sizes.
