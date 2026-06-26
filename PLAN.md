# PLAN.md

Project plan and roadmap for the **hydrogen-remix** storefront (team **design4pro**).
This is a living document — update it as scope and priorities change.

> Linear project: **Hydrogen Remix** · Tracking issue for this plan: [D4PRO-62](https://linear.app/design4pro/issue/D4PRO-62/base-setup)

## Goal

Build the **design4pro** headless storefront on **Shopify Hydrogen + React Router v7**,
deployed to **Shopify Oxygen**. Start from the official Hydrogen skeleton and evolve it
into a production storefront whose **information architecture and visual design mirror
[carhartt-wip.com](https://www.carhartt-wip.com/)**.

## Current state (as of 2026-06-26)

- ✅ Scaffolded from the Hydrogen skeleton template (commit `d626ce4` onward).
- ✅ Core storefront routes generated: home, products, collections, cart, search,
  pages, blogs, policies, sitemap/robots, plus the full `account.*` (Customer Account
  API) section.
- ✅ Project renamed to `hydrogen-remix`; Vite `~/` alias fixed (`cf2740a`).
- ✅ Stack pinned: Hydrogen `2026.4.3`, React Router `7.16.0`, React `18`, Vite `8`.
- ⏳ No visual design system yet — UI is still the unstyled skeleton.
- ⏳ No tests; no `.env.example`; no CI/deploy pipeline configured.

## Roadmap

### Phase 0 — Scaffold  ✅ done
Hydrogen skeleton + generated routes + tooling. (commits `d626ce4`–`cf2740a`)

### Phase 1 — AI/docs foundation  🚧 in progress — [D4PRO-62](https://linear.app/design4pro/issue/D4PRO-62/base-setup)
Establish the documentation baseline so every subsequent change has a reference:
- [x] `CLAUDE.md` — how to work in the repo (stack, rules, conventions, commands).
- [x] `ARCHITECTURE.md` — as-built system architecture of the current scaffold.
- [x] `DESIGN.md` — visual design-system baseline in `google-labs-code/design.md` format
      (tokens; the real system lands with D4PRO-63).
- [x] `PLAN.md` — this document.
- [ ] `.env.example` documenting required environment variables.
- [ ] Wire the store: confirm Storefront API credentials, link a real shop
      (`PUBLIC_STORE_DOMAIN`, tokens), verify `npm run dev` renders live product data.

**Exit criteria:** a new contributor (human or AI) can clone, read the four docs, run
the dev server, and understand both the current architecture and the direction.

### Phase 2 — Carhartt WIP clone  ⏭️ next — [D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63/clone-httpswwwcarhartt-w-ipcom)
Reproduce the **structure and design** of carhartt-wip.com on top of this Hydrogen base.
D4PRO-63 will **update `DESIGN.md` and refine `PLAN.md`** with the concrete breakdown.
Anticipated work:
- Audit carhartt-wip.com: IA (navigation, collection/product page layouts, search, cart,
  account), visual language (typography, color, spacing, imagery), and interaction patterns.
- Define a design system / component library (tokens, typography, layout primitives).
- Rebuild `Header`/`Footer`/`PageLayout` and key templates (home, collection, product,
  cart, search) to match.
- Preserve Hydrogen data patterns (loaders, Storefront API, codegen) — change the
  presentation layer, not the data layer.

### Phase 3 — Production hardening  🔜
- Performance budgets & Core Web Vitals (deferred loaders and `shouldRevalidate` are
  already in place; add measurement).
- SEO: meta tags, structured data, sitemap already scaffolded — extend.
- Accessibility audit.
- Customer Account API local-dev setup (public domain) and checkout domain.
- Tests (framework TBD — see `CLAUDE.md` → Testing).
- CI + Oxygen deployment pipeline.

## Decisions log

- **Hydrogen + React Router v7 over Remix.** Project follows Hydrogen's current
  React Router integration; never use `@remix-run/*` or `react-router-dom` imports.
- **JavaScript + JSDoc over TypeScript.** Matches the skeleton; types arrive via codegen
  `.d.ts`. Revisit if type coverage becomes a burden.
- **Visual target = Carhartt WIP.** Establishes the design north star (Phase 2).

## Open questions

1. Is there a live Shopify store / Storefront API token for design4pro, or a dev shop?
2. Should the clone be pixel-faithful to Carhartt WIP, or Carhartt-WIP-*inspired* with
   design4pro branding? (Decide at the start of Phase 2.)
3. Branding assets (logo, fonts, color palette, imagery) for design4pro — where do they
   live, and how much carries over from Carhartt WIP?
4. Multi-locale/multi-currency scope — single `EN/US` for now (see `DESIGN.md`); expand later?
5. Testing framework preference (Vitest? Playwright for the storefront?) — none set yet.

## How to update this plan

- Add a `## Decisions log` entry whenever an architectural or scope call is made.
- Move items between phases as priorities shift; keep checkboxes honest.
- Phase 2 ([D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63)) is expected to
  rewrite the Phase 2 and Phase 3 sections with concrete, audited tasks.
