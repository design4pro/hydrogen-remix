# CLAUDE.md

Guidance for AI coding agents (Claude Code, Cursor, etc.) working in this repo.
For the visual design system see [DESIGN.md](./DESIGN.md). For the product roadmap see [PLAN.md](./PLAN.md).

## What this is

`hydrogen-remix` is a Shopify **Hydrogen** headless storefront built on **React Router v7** (running on Shopify **Oxygen**). It started from the Hydrogen "Skeleton" template and contains a minimal-but-complete set of commerce routes (home, products, collections, cart, search, account, blogs, pages, policies, sitemap).

> ⚠️ Despite the name containing "Remix", this project runs on **React Router v7**, not Remix. See the import rules below — this is the single most common mistake.

## Tech stack

| Layer | Choice | Version |
| --- | --- | --- |
| Storefront framework | `@shopify/hydrogen` | `2026.4.3` |
| Web framework / routing | `react-router` (v7 framework mode) | `7.16.0` |
| Runtime / deploy | Shopify Oxygen (`@shopify/mini-oxygen` local) | `4.1.0` |
| Bundler | Vite | `^8.0.1` |
| UI runtime | React | `^18.3.1` |
| Language | **JavaScript + JSDoc** (typed via generated `.d.ts` + `@total-typescript/ts-reset`) | TS `^5.9.2` tooling only |
| CLI | `@shopify/cli` | `3.93.2` |
| Node | `^22 \|\| ^24` (per `engines`; ignore the "Node 18" line in the stock README) | |

There is **no `tsconfig.json`** — JS path/type config lives in `jsconfig.json`, and types are generated into `*.generated.d.ts`.

## Commands

```bash
npm run dev        # local dev server (mini-oxygen) + GraphQL codegen
npm run build      # production build + codegen
npm run preview    # preview the production build
npm run lint       # eslint (./*.{js,jsx} and app/**)
npm run codegen    # regenerate storefrontapi.generated.d.ts + react-router route types
```

- `dev`/`build` already run codegen; you rarely need `npm run codegen` on its own — use it after editing GraphQL fragments/types only.
- Local dev expects Oxygen env vars (see below). Run via `shopify hydrogen dev` so the CLI injects store credentials.

## Project structure

```
server.js                       Oxygen worker entry (fetch handler)
react-router.config.js          RR preset = @shopify/hydrogen/react-router-preset
vite.config.js                  Vite plugins: hydrogen(), oxygen(), reactRouter() + ~/ alias
jsconfig.json                   JS path/type config (~/* → app/*)
.graphqlrc.js                   GraphQL codegen projects (storefront + customer-account)
app/
  root.jsx                      Root layout, loaders (critical+deferred), ErrorBoundary, shouldRevalidate
  routes.js                     flatRoutes() + hydrogenRoutes() wrapper
  entry.{client,server}.jsx     RR entry points
  routes/                       File-based routes (see Routing below)
  components/                   Hydrogen UI components (Header, Aside/cart drawer, ProductForm, …)
  graphql/customer-account/     Customer Account API queries/mutations
  lib/                          context, session, fragments, search, variants, redirect, orderFilters
  styles/                       reset.css + app.css (plain CSS, no Tailwind/CSS-in-JS)
storefrontapi.generated.d.ts    ← generated, do not edit by hand
customer-accountapi.generated.d.ts
```

## Architecture (how a request flows)

1. **Edge entry (`server.js`)** — Oxygen calls `fetch(request, env, executionContext)`.
2. **Context (`app/lib/context.js`)** — `createHydrogenRouterContext()` builds the per-request Hydrogen context: `storefront`, `cart`, `customerAccount`, `session` (`AppSession`), `cache` (`caches.open('hydrogen')`), `i18n` (hardcoded `EN/US`), `waitUntil`. Throws if `SESSION_SECRET` is missing. Delivered to routes as `args.context` (both `context.storefront` and `context.get('storefront')`); `cart` shape is fixed by `CART_QUERY_FRAGMENT`.
3. **Routing (`app/routes.js`)** — `hydrogenRoutes([...await flatRoutes()])`; file-based routes under `app/routes/`.
4. **Data (loaders/actions)** — split critical (awaited, blocks TTFB) + deferred (streamed via `<Suspense>`/`<Await>`); see conventions below.
5. **Response** — commit the session cookie if `session.isPending`; on **404**, fall back to `storefrontRedirect()` against the store's URL redirects.
6. **Render** — SSR React 18 via React Router v7 (`hydrogenPreset`); `entry.client.jsx` hydrates.

Two GraphQL APIs, both typed by codegen: **Storefront API** (catalog/cart/content) and **Customer Account API** (auth'd account under `app/graphql/customer-account/`).

Key trade-offs: JS+JSDoc over TS (lighter toolchain, leans on generated `.d.ts`); critical/deferred loader split for fast TTFB (deferred loaders must never throw); cookie sessions with an `isPending` commit flag; single-market i18n for now.

## Hard conventions (follow the existing code)

**1. Import from `react-router`, never Remix or `react-router-dom`.**
This is enforced by `.cursor/rules/hydrogen-react-router.mdc`.

```js
// ✅ correct
import {useLoaderData, Link, Form, useNavigate, useActionData} from 'react-router';
// ❌ wrong — no @remix-run/* packages exist here
// ❌ wrong — do not import from 'react-router-dom'
```

**2. `~/` = `app/`.** e.g. `import {foo} from '~/lib/fragments'`.
The alias is registered explicitly in `vite.config.js` (`resolve.alias`) because the `jsconfig` path mapping is not reliably applied by the current Vite/Rolldown resolver. **Do not delete that alias** — every `~/` import breaks without it.

**3. Split loaders into critical + deferred** (see `app/root.jsx`, `app/routes/_index.jsx`):

```js
export async function loader(args) {
  const deferredData = loadDeferredData(args);   // NOT awaited — streamed
  const criticalData = await loadCriticalData(args); // awaited, blocks TTFB
  return {...deferredData, ...criticalData};
}
```
Render deferred data with `<Suspense><Await resolve={promise}>{…}</Await></Suspense>`. Deferred loaders must `.catch()` and return `null` — **never** throw, or the page 500s.

**4. GraphQL is typed via codegen.** Co-locate queries in `#graphql` template strings inside routes or in `app/graphql/`. Reference generated types with JSDoc:
```js
/** @typedef {import('storefrontapi.generated').ProductFragment} ProductFragment */
```
Storefront schema is configured in `.graphqlrc.js` (project `default`); Customer Account API is project `customer` under `app/graphql/customer-account/`.

**5. Cart fragment is centralized.** `CART_QUERY_FRAGMENT` in `app/lib/fragments.js` is passed into `createHydrogenContext({cart: {queryFragment}})` in `app/lib/context.js`. Changing cart fields means editing that fragment.

**6. Typing style = JSDoc `@param`/`@typedef` + `Route.*` types.** Each route ends with:
```js
/** @typedef {import('./+types/<route>').Route} Route */
/** @typedef {ReturnType<typeof useLoaderData<typeof loader>>} LoaderReturnData */
```

## Environment variables

Injected by Oxygen / the Shopify CLI at runtime (`.env` is gitignored):

| Var | Required | Used for |
| --- | --- | --- |
| `SESSION_SECRET` | ✅ **Yes** — `context.js` throws if missing | Cookie session signing |
| `PUBLIC_STORE_DOMAIN` | For live shop | Storefront API host / shop linking |
| `PUBLIC_STOREFRONT_API_TOKEN` | For live shop | Storefront API access |
| `PUBLIC_CHECKOUT_DOMAIN` | Checkout | Web checkout redirect |
| `PUBLIC_STOREFRONT_ID` | Analytics | Shop analytics |
| `NODE_ENV` | — | Build mode |

If `PUBLIC_STORE_DOMAIN` is unset the home page shows a `<MockShopNotice>` and treats the shop as unlinked (mock data).

## Gotchas

- **`shouldRevalidate` in `root.jsx` returns `false` by default** for performance. Root loader data is NOT re-fetched on sub-navigations — only on mutations or explicit `useRevalidator`. If root data appears stale, that's why.
- **`server.js` does storefront redirects on 404** via `storefrontRedirect(...)`. Keep that fallback.
- **Session cookie is committed only when `session.isPending`** (`server.js`). Mutations that write session data must go through `session.set`/`session.unset` (which flip `isPending`).
- **i18n is hardcoded** to `{language: 'EN', country: 'US'}` in `app/lib/context.js`. Localization (URL subpaths / locale detection) is not wired up yet.
- **`build.assetsInlineLimit: 0`** in Vite — intentional, to allow a strict CSP (no base64-inlined assets).
- **No test runner or CI is configured yet.**

## Code style

- Prettier via `@shopify/prettier-config`; ESLint flat config in `eslint.config.js`.
- Match surrounding files: 2-space indent, no semicolons, JSX over template strings, JSDoc on exported functions/components.
- When fixing CJS/ESM interop errors in deps, add them to `ssr.optimizeDeps.include` in `vite.config.js` (not to a global).
