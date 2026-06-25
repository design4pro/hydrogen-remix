# PLAN.md

Roadmap for taking `hydrogen-remix` from a scaffolded Hydrogen Skeleton to a production storefront.
For architecture & dev conventions see [CLAUDE.md](./CLAUDE.md); for the visual design system see [DESIGN.md](./DESIGN.md).

> **This is a living document.** It reflects a sensible default path for a Hydrogen storefront, not a committed product spec. Refine phases/scope with product & design input, then keep the status column current as work lands.

## Status legend
- `[x]` done · `[~]` in progress · `[ ]` not started

---

## Phase 0 — Foundation ✅
The base Hydrogen skeleton, scaffolded and project-named.

- [x] Scaffold Hydrogen (React Router v7) skeleton template
- [x] Rename project to `hydrogen-remix`
- [x] Generate core routes (products, collections, cart, search, account, content)
- [x] Fix `~/` path alias resolution in Vite config
- [x] AI project setup: [CLAUDE.md](./CLAUDE.md), [DESIGN.md](./DESIGN.md), [PLAN.md](./PLAN.md) *(this issue: D4PRO-62)*

## Phase 1 — Environment & store connection
Wire the storefront to a real Shopify store so the mock-shop notice disappears.

- [ ] Create/select the Shopify store + a Storefront API channel & token
- [ ] Configure Oxygen env vars (`SESSION_SECRET`, `PUBLIC_STORE_DOMAIN`, `PUBLIC_STOREFRONT_API_TOKEN`, `PUBLIC_CHECKOUT_DOMAIN`, `PUBLIC_STOREFRONT_ID`)
- [ ] Validate cart, checkout redirect, and Customer Account API login against the live store
- [ ] Add a `.env.example` (no secrets) and document local `shopify hydrogen dev` setup
- [ ] Set up `main-menu` and `footer` menu handles the root loaders expect

## Phase 2 — Visual identity & theming
Replace skeleton styling with the brand's design system.

- [ ] Define tokens (color, type scale, spacing, radius) in `app/styles/`
- [ ] Apply brand styling to Header, Footer, PageLayout, and the cart drawer (`Aside.jsx`)
- [ ] Brand the home page hero / featured collection
- [ ] Favicon, OG/social images, fonts, `lang`/`dir` in `root.jsx`
- [ ] Responsive pass across all routes (mobile-first)

## Phase 3 — Core commerce UX
Make the shopping flows feel finished.

- [ ] Product page: variant selection, galleries, SEO variant URLs (already partially built in `ProductForm.jsx`)
- [ ] Collection listing + filtering/sorting
- [ ] Cart drawer + `/cart` page parity (line edits, discounts, gift cards)
- [ ] Predictive + full search results (`guides/predictiveSearch`, `guides/search`)
- [ ] Customer account flows: orders, addresses, profile (routes exist; verify UX)
- [ ] Content: blogs, pages, policies

## Phase 4 — Performance & SEO
Production-grade speed and discoverability.

- [ ] Audit cache strategies per loader (`CacheLong/Short/None`) and subrequest batching
- [ ] Image sizing/`sizes`, preconnect/lazy-load (already preconnects to `cdn.shopify.com`, `shop.app`)
- [ ] Streaming: ensure all below-the-fold data is deferred + gracefully degrades
- [ ] Sitemap (`/sitemap.xml`, `sitemap.$type.$page[.xml]`) + `/robots.txt` validated
- [ ] Meta tags, canonical URLs, structured data (product/article JSON-LD)
- [ ] Core Web Vitals pass on the critical paths (home, PDP, collection)

## Phase 5 — Analytics & marketing
- [ ] Connect Hydrogen `Analytics` provider to the intended analytics/GTM
- [ ] Web pixels / server-side events for key flows (view, add-to-cart, checkout, purchase)
- [ ] Email capture / newsletter integration
- [ ] Market/localization strategy decision (keep EN/US or adopt multi-market — see `i18n` in `context.js`)

## Phase 6 — Hardening, CI & deploy
- [ ] Set up CI: `npm run lint`, `npm run build`, type/codegen checks on PRs
- [ ] Add a test strategy (e.g. Playwright smoke for key flows, Vitest for `lib/`)
- [ ] Error/edge states: 404 layout, out-of-stock, empty cart/collection, API errors
- [ ] CSP review (we already set `assetsInlineLimit: 0` to allow a strict CSP)
- [ ] Oxygen production deploy + custom domain, secrets rotation, monitoring

## Cross-cutting
- [ ] Decide on a branch/PR workflow and link Linear issues to branches/PRs
- [ ] Decide Tailwind vs. plain CSS vs. CSS Modules before Phase 2 lands (currently plain CSS)
- [ ] Decide TypeScript migration (JSDoc today) — yes/no/when

---

### Suggested near-term ordering
Phase 1 (real store) → Phase 2 (theming) → Phase 3 (commerce UX) in parallel with Phase 4 (perf/SEO). Phases 5–6 once the store is shoppable end-to-end.
