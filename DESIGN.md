# DESIGN.md

Architecture and design document for **hydrogen-remix**, the **design4pro** storefront.
This describes the **as-built** architecture of the current Hydrogen skeleton scaffold.
The visual / information-architecture design (cloning [carhartt-wip.com](https://www.carhartt-wip.com/))
is a separate effort tracked in [D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63/clone-httpswwwcarhartt-w-ipcom)
and will be appended here once defined.

> For day-to-day working rules see `CLAUDE.md`; for the roadmap see `PLAN.md`.

## 1. Overview

A **headless Shopify storefront**:

- **Frontend:** React 18 single-page app rendered on the server (SSR) by **React Router v7**.
- **Data:** Shopify **Storefront API** (catalog, cart, search) and **Customer Account API**
  (accounts, orders, addresses) over GraphQL.
- **Runtime/host:** **Shopify Oxygen** — an edge worker environment. The app is a single
  `fetch(request, env, executionContext)` handler.
- **Build:** Vite, orchestrated by the Hydrogen + Oxygen + React Router Vite plugins.

```
Browser ──HTTPS──▶ Oxygen worker (server.js)
                        │
                        ▼
            createHydrogenRouterContext()   ── app/lib/context.js
                        │   (storefront, cart, customerAccount, session, cache, i18n)
                        ▼
            createRequestHandler(react-router) ── route matching + SSR
                        │
                        ▼
                 Route loaders ──▶ Storefront / Customer Account APIs (GraphQL)
                        │
                        ▼
                 HTML response  ──▶ storefrontRedirect() on 404
```

## 2. Request lifecycle

1. **Entry — `server.js`.** Oxygen invokes the exported `fetch` handler with the
   `Request`, the `Env` (env vars), and an `ExecutionContext` (`waitUntil`).
2. **Context — `app/lib/context.js` → `createHydrogenRouterContext`.**
   - Validates `SESSION_SECRET` (throws if missing).
   - Opens the `hydrogen` cache and initializes `AppSession` in parallel.
   - Calls `createHydrogenContext({...})` with `env`, `request`, `cache`, `waitUntil`,
     `session`, i18n (`EN/US`), and the cart query fragment.
   - Returns a `HydrogenRouterContextProvider` exposing `storefront`, `customerAccount`,
     `cart`, `session`, `cache`, `env`, plus any `additionalContext`.
3. **Routing — React Router.** `createRequestHandler({build, getLoadContext})` matches
   the request to a route module (file-based, see §5) and runs its `loader`, injecting
   the Hydrogen context as `args.context`.
4. **Render — SSR.** The matched route + `app/root.jsx` render to HTML.
5. **Cookie commit.** If `context.session.isPending`, the handler sets the `Set-Cookie`
   header via `session.commit()`.
6. **404 fallback.** On a 404, `storefrontRedirect()` consults the Storefront API for a
   Shopify-managed redirect before returning the 404.

## 3. Architectural decisions

### 3.1 Hydrogen on React Router v7 (not Remix)
The project uses Hydrogen's official React Router integration. All framework imports come
from `react-router` / `@react-router/*`; `@remix-run/*` and `react-router-dom` are
forbidden (enforced by convention + `.cursor/rules`). React Router config uses the
`hydrogenPreset` (`react-router.config.js`) for validated performance defaults.

### 3.2 JavaScript + JSDoc, types via codegen
No TypeScript compiler in the build (`checkJs: false`). Type information is provided by:
- **JSDoc** annotations in-route (`@param {Route.LoaderArgs}`, `@typedef {ReturnType<typeof useLoaderData<typeof loader>>} LoaderReturnData`).
- **Generated `.d.ts`** from Hydrogen codegen (`storefrontapi.generated.d.ts`,
  `customer-accountapi.generated.d.ts`) and React Router route types (`.react-router/`).
These give editor/IDE support without a compile step. Generated files are never hand-edited.

### 3.3 Flat file-based routing
`app/routes.js` wraps `@react-router/fs-routes`' `flatRoutes()` in `hydrogenRoutes()`.
Routes are derived from filenames — no central route table. Adding a file under
`app/routes/` adds a route; types regenerate on `npm run dev`/`codegen`.

### 3.4 Critical / deferred loader split
Every data-loading route splits its `loader` into:
- `loadCriticalData` — awaited; above-the-fold; may throw (page errors if it fails).
- `loadDeferredData` — returns **promises** (not awaited); streamed to the client and
  resolved with `<Await>`/`<Suspense>`; must **never throw** (`.catch()` so the page still renders).

This is the primary performance pattern: it minimizes time-to-first-byte while keeping
below-the-fold data non-blocking. See `app/root.jsx` and `app/routes/_index.jsx`.

### 3.5 Root revalidation opt-out
`app/root.jsx` exports a `shouldRevalidate` that returns `false` by default, revalidating
only on non-GET mutations and explicit `useRevalidator` calls. This prevents re-fetching
root data (header/footer/cart) on every navigation. The tradeoff (UI can go stale) is
documented inline; change deliberately.

### 3.6 Single source of presentation: `PageLayout`
`root.jsx` wraps the `<Outlet />` in `<Analytics.Provider>` → `<PageLayout>`, which mounts
the shared `Header`/`Aside`/`Footer` chrome. Route content renders inside the outlet.

## 4. Directory layout

```
server.js                     Oxygen fetch handler (entry)
app/
  root.jsx                    Root layout + loader + ErrorBoundary
  routes.js                   hydrogenRoutes(flatRoutes())
  entry.client.jsx            Browser entry (hydration)
  entry.server.jsx            SSR entry
  routes/                     Flat file routes (catalog, account, etc.)
  components/                 Shared UI components (Header, CartMain, ProductForm, …)
  lib/
    context.js                createHydrogenRouterContext
    session.js                AppSession (cookie session storage)
    fragments.js              Shared GraphQL fragments (cart, header, footer)
    redirect.js / search.js / orderFilters.js / variants.js   Helpers
  graphql/customer-account/   Customer Account API queries & mutations
  styles/                     Plain CSS (app.css, reset.css), imported with ?url
  assets/
```

## 5. Routing conventions (examples)

| File                                | Path                     | Notes                                  |
| ----------------------------------- | ------------------------ | -------------------------------------- |
| `routes/_index.jsx`                 | `/`                      | Home                                   |
| `routes/products.$handle.jsx`       | `/products/:handle`      | Dynamic segment                        |
| `routes/collections.$handle.jsx`    | `/collections/:handle`   |                                        |
| `routes/account.jsx` + `account._index.jsx` | `/account`        | Nested layout + index                  |
| `routes/account.orders.$id.jsx`     | `/account/orders/:id`    | Nested dynamic                         |
| `routes/account_.login.jsx`         | `/account/login`         | `_` escapes nesting                    |
| `routes/cart.$lines.jsx`            | `/cart/:lines`           |                                        |
| `routes/[robots.txt].jsx`           | `/robots.txt`            | Escaped/raw path                       |
| `routes/$.jsx`                      | splat                    | Catch-all                              |

## 6. Data layer

- **Storefront API** via `context.storefront.query(GQL, {variables, cache})`.
  Use cache strategies (`CacheLong()`, `CacheShort()`, `CacheNone()`).
- **Customer Account API** via `context.customerAccount` (auth state: `isLoggedIn()`).
  Documents live in `app/graphql/customer-account/`.
- **Cart** via `context.cart` (uses `CART_QUERY_FRAGMENT` from `app/lib/fragments.js`).
- **GraphQL authoring:** `#graphql` template strings, co-located with the consumer;
  shared fragments in `app/lib/fragments.js`. Always pass i18n through
  `@inContext(country: $country, language: $language)`.
- **Codegen** (`@shopify/hydrogen-codegen`, configured in `.graphqlrc.js`) projects:
  `default` (Storefront, everything except `app/graphql/`) and `customer`
  (Customer Account API). Output → `*.generated.d.ts`.

## 7. State & sessions

- **Sessions:** `AppSession` (`app/lib/session.js`) — cookie session storage created per
  request via `AppSession.init`. Mutators (`set`/`unset`) set `isPending`; `server.js`
  commits the cookie only when pending. Used for cart identity and customer auth state.
- **Customer auth:** OAuth-style flow under `account_.login` / `account_.authorize` /
  `account_.logout`; protected pages under the `account.*` nested layout.
- **Client state:** React Router data hooks (`useLoaderData`, `useActionData`,
  `useNavigation`, `useSubmit`); no external state library.

## 8. Internationalization

Single locale for now: `{language: 'EN', country: 'US'}` set in `app/lib/context.js`.
Queries opt into i18n via `@inContext`. Multi-locale would require locale detection
(URL/cookie) at context creation. See `PLAN.md` open questions.

## 9. Styling

Plain CSS — `app/styles/reset.css` + `app/styles/app.css`, imported as URLs
(`?url`) and applied in the `Layout` component (not `links`) to avoid an HMR insertBefore
bug. No CSS framework / design tokens yet; a design system is expected as part of the
Carhartt WIP clone ([D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63/clone-httpswwwcarhartt-w-ipcom)).

## 10. Performance & caching

- Deferred (streamed) loaders for below-the-fold data (§3.4).
- Root revalidation opt-out (§3.5).
- Per-query Storefront cache strategies (§6).
- `assetsInlineLimit: 0` in Vite to allow a strict Content-Security-Policy without
  base64-inlined assets.
- `@shopify/hydrogen` `<Analytics.Provider>` wires shop + cart analytics.

## 11. Deployment

Target: **Shopify Oxygen**. `npm run build` produces the worker build; `npm run preview`
runs it locally via mini-oxygen. CI/CD is not yet configured (see `PLAN.md` Phase 3).

## 12. Security

- `SESSION_SECRET` is mandatory and validated at boot.
- Sessions are `httpOnly`, `sameSite: lax`.
- Strict CSP compatible (no inlined assets).
- Env vars are read from the Oxygen `Env` / local `.env` (gitignored); no `.env.example`
  yet (planned in Phase 1).

## 13. What's intentionally out of scope here

Visual design, component look-and-feel, and the Carhartt-WIP-aligned information
architecture. Those are defined and documented under [D4PRO-63](https://linear.app/design4pro/issue/D4PRO-63/clone-httpswwwcarhartt-w-ipcom),
which will extend this document with a `## Visual design system` section and update
the affected architectural sections (styling, component library, templates) accordingly.
