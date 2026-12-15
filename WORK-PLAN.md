# Kheengz: work plan

Phases build in dependency order. Decisions are in [docs/decisions.md](docs/decisions.md); the research is in
[docs/brainstorm/](docs/brainstorm/README.md).

## Phases

| Phase | What ships | Status |
| --- | --- | --- |
| **0. Foundation** | Workspace; Laravel 13 API and Next.js 16 app from the official installers; core packages installed and published; GiftNest foundation copied (ULIDs, audit trail, enums, serial counters, OTP, queues, Reverb, roles, dashboard shell, standard table, e2e) | done (15 Nov 2026) |
| **1. MVP** | Shop types, brand, homepage sections and `<shop>.kheengz.com` (D19); product video and TikTok links (D20); share sheet, link previews, status cards, QR posters, source-tagged links (D21); shop profile and brand tokens; vendors with their payout number or bank account; categories; products, variants, photos; stock per location; storefront (home, category, search, product, cart, Buy now, one-page checkout); MarzPay and OlyCash (buyer picks) + pay on delivery; order tracking by phone; orders split per vendor; vendor delivery areas and riders; instant payouts with fees taken from the vendor's share (D22); what vendors owe from pay on delivery, and hiding unpaid shops (D14); SMS; admin and vendor dashboards | **in progress**: steps 1 to 6 of 7 done (14 Dec 2026); see the Phase 1 checklist |
| **2. Grow** | Promo video maker, catalogue feeds, shoppable reels, own domains, resellers, AI listing from a photo (plan-shop-identity-and-marketing.md); coupons, reviews, wishlist, Meilisearch, vendor plans, card payments, returns, WhatsApp order button, pickup points; **restaurants and food places** (D54: a Restaurant shop type, a menu of dishes, add-ons with their own prices such as "extra cheese", opening hours and preparation time) | |
| **3. Mobile and scale** | Expo app (buyer, then vendor); hosted multi-shop (tenancy); suppliers and purchase orders; same product from several vendors | |

## Phase 0 checklist

- [x] Workspace folder, `CLAUDE.md`, `README.md`, `docs/decisions.md`, `.claude/commands` (handoff), code-workspace
- [x] `kheengz-laravel` from `composer create-project laravel/laravel` (13.42.0), MySQL database `kheengz`
- [x] API packages installed with their own installers / `vendor:publish` (Sanctum via `install:api`, Reverb via
      `install:broadcasting`, Spatie permission + activitylog configs and migrations, query-builder, Scramble config,
      kreait Firebase, Boost guidelines + skills; Pest 5, Larastan level 5 with no baseline, Pint). Pint, Larastan and
      the starter tests pass. The permission / activity log migrations are published but **not run**: they get ULID
      keys with the foundation.
- [x] `kheengz-nextjs` from `create-next-app@latest` (16.4.6), web packages installed (PrimeReact held at 10: D11),
      `lib/firebase.ts`, type check clean
- [x] Git: three repos with their GitHub remotes; work on `farouk` (first commits on `main`)
- [x] Firebase dev / prod keys set and validated (D10)
- [x] ~~VAPID keys~~: web push is optional, not in the MVP (D18)
- [ ] `.env.example` additions as modules land (MarzPay and OlyCash keys, SMS)
- [x] **API foundation from GiftNest** (15 Nov 2026): ULID users and permission tables, audit trail with
      visitor origin (D29: DB-IP City Lite), sign-in by email / phone / username, email codes, password
      reset by email and SMS, users, roles (Admin, Staff, Vendor), notifications bell, queues admin, activity
      logs, buyer rate limits, `SerialCounter` from Alpha (never reuses a number), Kheengz-branded emails in
      the Royal colours, 36 routes. Pint clean, Larastan level 5 with 0 errors and no baseline, 35 tests pass.
- [x] **Web foundation from GiftNest** (15 Nov 2026): dashboard shell (Admin, Staff, Vendor), sign-in and reset,
      standard table, Filters, Export (SheetJS 0.20.3 from its CDN), notifications bell, users / roles / queues /
      audit trail screens (with a Where column and the DB-IP credit, D29), profile, a storefront home, Playwright.
      Every page prerendered static with Cache Components; the session read in the browser only; PrimeReact's
      theme in a cascade layer and never on the storefront (D30). Type check, ESLint with no rule switched off,
      `next build` and 13 browser tests pass; no console or hydration errors.
- [x] API docs started from GiftNest's and Alpha's, trimmed to what applies (`kheengz-laravel/docs/README.md`)
- [x] Web docs (`kheengz-nextjs/docs/README.md`: sessions and Cache Components, dashboard patterns, e2e).
      Printing comes with receipts (Phase 1)

**Stop point (reached 15 Nov 2026):** both apps run, sign-in works with Admin seeded, the dashboard shell and an
empty storefront home render, all foundation tests green. Then Phase 1 starts with the data model in plain words
for sign-off.

## Phase 1 checklist

Built in the order of [docs/plan-data-model.md](docs/plan-data-model.md) section 10 (agreed 15 Nov 2026, D31-D35).
Each step ships with its screens, tests and docs before the next starts.

- [x] **1. Vendors and shops** (16 Nov 2026). API: vendors, papers, members, payout destinations (Mobile Money
      checked by MarzPay's name lookup, banks by `bank-transfer/validate`, both against the owner's name), shops
      with their own review, locations, platform settings (`kheengz-laravel/docs/vendors-and-shops.md`).
      Web: Sell on Kheengz (`/sell`), My business, the shop workspace, vendor review, shops list, platform
      settings; the dashboard shell keeps URL reads out of its prerender (`useAppRouter`). Tests: 75 Pest,
      17 Playwright including the whole seller journey.
- [x] **2. Catalogue** (22 Nov 2026). API: the Admin's category tree with attributes that flow down,
      attributes, units (each shop type's first), category requests answered once, shop sections, products
      saved whole (options, variants, price breaks, details; ids kept across edits), Draft until fit for
      sale, hidden not deleted, taken down by Kheengz until allowed again; photos re-encoded to WebP with
      metadata stripped, from uploads or links (`kheengz-laravel/docs/catalogue.md`, D36). A starting
      catalogue is seeded. Web: Catalogue pages (categories, attributes, units, requests), each shop's
      products, the product editor with photos and status. Tests: 109 Pest, 19 Playwright.
- [x] **3. Stock** (23 Nov 2026). API: a level per variant per location (on hand, held), a movement for every
      change with the figures after it, changed only by `StockLedger` (locked, nothing below zero, never more
      held than on hand; hold, release and sell ready for orders); received, counted, damaged, returned and
      moved by hand; low and out alerts; history that keeps its variants and locations
      (`kheengz-laravel/docs/stock.md`, D37). Web: each product's Stock card with history, stock settings per
      variant, a stock column on products, each shop's Stock page (running low, none free). Tests: 121 Pest,
      19 Playwright.
- [x] **4. Shop look** (5 Dec 2026). API: each shop's look (logo, banner, two colours with the main one readable
      on white, fonts, corners, tagline, the shop type's palette by default) and homepage blocks of fixed kinds,
      ordered with Up and Down; one on-sale rule behind the public storefront (home, categories with counted
      filters, search, a shop's page, sections, products, a product page with stock told as a state); the
      vendor's preview (`kheengz-laravel/docs/storefront.md`, D38). Web: the marketplace and shop pages, each shop
      in its own colours, fonts and corners, at `<shop>.kheengz.com` through the proxy; the product page with
      variants, price breaks, stock, sharing and Order on WhatsApp until checkout; the Look page and preview
      (`kheengz-nextjs/docs/storefront.md`). Tests: 141 Pest, 20 Playwright.
      Then (7 Dec 2026): Next.js 16.5.0; pages cached until the API says they changed and real 404s for shops and
      products (D39); every list ends on its id and the suite runs on MySQL too (`docs/lessons.md`); a demo shop
      seeder. Tests: 148 Pest, 21 Playwright on a production build.
- [x] **5. Orders** (10 Dec 2026). API: buyers without accounts (a phone code once, then a 90-day token),
      saved addresses, Kheengz's delivery areas by region and each shop's terms (fee, usual time, pay on delivery
      up to a limit, collection); one checkout split into shop orders, placed once per checkout id, stock held
      at placing and sold or released at the end; each shop moves its part (confirm, pack, out with a rider,
      delivered, came back) and the buyer may cancel until it is confirmed; a reminder at 2 hours and a cancel at
      24; SMS to buyer and shop at each step (`kheengz-laravel/docs/orders.md`, D40). Web: cart, one-page
      checkout, the order page, My orders and Track at 393 px; the dashboard's orders, riders, a shop's delivery
      and the Admin's delivery areas (`kheengz-nextjs/docs/orders.md`). Tests: 176 Pest (SQLite and MySQL),
      22 Playwright on a production build.
- [x] **6. Money** (10 Dec 2026). API: one online payment per checkout through the gateway the buyer picks
      (MarzPay or OlyCash behind `PaymentGateway`, a sandbox in dev), parts paid online wait hidden from the shop
      until paid and are cancelled unpaid after an hour; a signed ledger per shop (sale, gateway fee, commission,
      payout fee, payout, refunds, adjustments), the whole balance paid out to a verified destination at once, a
      refused payout tried three times; commission owed on pay on delivery; a cancelled paid part owes the buyer a
      refund, recorded by Kheengz; debt paid by a prompt, the shop warned at 80% of its limit and hidden over it
      (`kheengz-laravel/docs/payments.md`, D41). Web: paying at checkout and from the order page, a shop's Money
      page, Kheengz's Money overview, Payments, Payouts and Refunds; buttons on the right (dashboard-patterns
      §23); a sidebar that fits a laptop folded (§24); the app's own icons. Tests: 191 Pest (SQLite and MySQL),
      26 Playwright on a production build.
      Then (10-11 Dec 2026, D42): nothing that grows is read whole. Categories and places open a level at a time
      and search every level; Uganda's register seeded (84,572 places, region to village); a shop's terms cover
      everything under a place, paged, and a shop asks for a missing place; checkout searches places on the
      server. Lists open on everything with any filter in the address; Notifications searched; a clear way back
      on every page; "In business since"; every rate limit counts on its own. Tests: 199 Pest (SQLite and MySQL),
      29 Playwright on a production build.
      Then (14 Dec 2026): buyers stay in a shop at `/shop/<shop>` and light and dark on the storefront (D43); every
      list searched, typed text never a pattern; the dashboard's home with a period bar, Needs you now, figure cards
      and charts, each figure opening its rows (D44); tests that never reach the outside world. The phone app
      started (`kheengz-mobile`, React Native with Expo, D9): sign in, the shop's orders and moving them on. Tests:
      205 Pest (SQLite and MySQL), e2e on a production build.
- [ ] **7. Counter sales**; SMS; product video and TikTok links
      Counter sales done (15 Dec 2026): the phone records walk-ins, phone calls and WhatsApp offline (D49), and the
      website's Orders page has **Record a sale** (`/dashboard/orders/record`, the same API, products searched with
      their stock); a sale paid there and then is marked paid (it was silently left unpaid before). Next: SMS, then
      product video and TikTok links.

## Still to settle (bloodykheeng)

Restaurants (D54): how add-ons are chosen (required or optional, how many), and whether they come before or after
counter sales. Everything else is in `docs/decisions.md` (D1-D54).
