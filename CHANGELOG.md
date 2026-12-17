# Changelog

## Unreleased

- **Recipe:** Stripe billing — webhook events are applied in order. Each row records the `event.created` of the last event applied (`lastEventAt`), and an older event is skipped, so a delayed `updated` can no longer mark a cancelled subscription active again. Re-running `apply.mjs` adds the field to an existing `subscriptions` table. An existing `convex/http.ts` is never overwritten, so merge the webhook route by hand: each `upsertFromStripe` call now needs `eventCreated: event.created`.
- **Recipe:** Stripe billing — `createCheckoutSession` sends idempotency keys, so a double click or a retried action gets the same Checkout session, and two tabs cannot create two Stripe customers for one user.
- **Security:** `items.add` enforces per-user limits: at most 500 items, and at most 20 adds a minute. A signed-in user could previously call the mutation in a loop and fill storage. Both checks use one bounded read of the `by_user` index, with no new table or package.
- **Fix:** the service worker only caches successful responses. Build assets are served cache-first, so one transient 404 or 500 used to be stored and served from then on; an error page could also replace the last good offline copy of a page.
- **Security:** dev-tooling advisories cleared: `cross-spawn` 7.1.2 (three Windows command-injection advisories) and `typescript-eslint` 8.74 with `minimatch` 11 (GHSA-cf2h-pxjq-68xw). `npm audit` now reports 0 vulnerabilities including dev dependencies.
- **Deps:** Next.js 16.5.0, eslint-config-next 16.5.0, concurrently 10.1.0. Dependabot holds TypeScript below 7 until `typescript-eslint` supports it.
- **Security:** `ws` is forced to 8.23+ through an npm `overrides` entry. Convex pins `ws` 8.21.0 exactly, which is affected by GHSA-37g9-w4hg-h9qr (memory exhaustion through unbounded automatic pong responses), so no Convex upgrade clears it. Remove the override once Convex ships a patched pin.
- **Deps:** lucide-react 0.577 → 1.x. Version 1 removed brand icons, so the GitHub mark is now an inline SVG in `src/components/github-icon.tsx`; the Stripe recipe's navbar patch follows the new import line. Clerk 7.10.10, Convex 1.51, tailwind-merge 3.7.1, shadcn 4.23.1, minimatch 11.0.10.
- **Security:** `items.add`/`items.update` and `userSettings.update` enforce the form limits server-side (title 200, note 2000, nickname 40 characters). The client `maxLength` alone was bypassable by calling the mutations directly.
- **Security:** the proxy matcher is Clerk's recommended form and now includes `/(api|trpc)(.*)`, so the first `/api` route a fork adds runs through `clerkMiddleware` instead of having `auth()` throw or run unauthenticated.
- **Recipe:** Stripe billing — `createCheckoutSession` rejects a user whose subscription is already `active` or `trialing`, so a repeated Upgrade click cannot create a second subscription; changes go through the Customer Portal.
- **Security:** `/og` share-card route hard-caps `title`/`subtitle` at the intended length and rejects query values over 500 characters with a 400. Previously a space-free value of any length skipped truncation and was rasterised in full on every request.

## 2026-10-15

- **Security:** upgraded Next.js 16.2.1 → 16.4.1, Clerk 7.0 → 7.9, Convex 1.34 → 1.46 and patched transitive packages: production dependencies went from 35 known advisories (4 critical) to 0. `shadcn` moved to devDependencies (it's a CLI; its remaining advisories have no upstream fix and never reach the browser).
- **Security:** partial CSP (`frame-ancestors`, `base-uri`, `object-src`) and `Cross-Origin-Opener-Policy`.
- **Fix:** settings panel no longer copies server state into local state in an effect (could clobber typing and re-rendered twice); error page navigates with `<Link>`.
- **Recipe:** Stripe billing — Checkout, Customer Portal, Convex HTTP-action webhook, `useSubscription()`, `<Paywall>`, `/billing`.
- **CI:** typecheck, lint, build, production audit, and every recipe applied to a clean checkout and built. Actions pinned to SHAs.
- **Docs:** `llms.txt`, SECURITY.md, CONTRIBUTING.md, issue and PR templates, Dependabot.

## 2026-10-08

First release: extracted from a production Next.js + Convex + Clerk app.
