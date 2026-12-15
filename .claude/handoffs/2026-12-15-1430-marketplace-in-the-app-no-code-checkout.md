# Handoff: phone step 3 done, counter sales on the web, no-code checkout (D47), the marketplace in the app (in progress)
_Date: 2026-12-15 14:30 · Author: Claude_

## Goal (bloodykheeng's words)
"Move along phone and dashboard hand in hand, bring the marketplace to mobile so we are on the same level, then finish
all work." Phone and website must offer the same things; the app opens on the marketplace (D46); then every phase.

## Where things stand
| Piece | State |
| --- | --- |
| Phone plan step 3 (products and stock offline, add/edit products, photos, quiet sync D50) | **Done, pushed** (laravel 55d26b3, nextjs 498eb48, mobile 650ec1e, workspace 17df648, notes 3a92a0a) |
| D52 category picker by shop type, D53 sections inside sections + limits in `config/catalogue.php`, D54 restaurants planned | **Done, pushed** in the commits above |
| Phase 1 step 7, counter sales on the website (`/dashboard/orders/record`) | **Done, not committed** (tested in Chrome) |
| Paid walk-ins saved unpaid (bug) + `Model::preventSilentlyDiscardingAttributes` | **Fixed, not committed** |
| Photo viewer on the web as a native `<dialog>` (top layer, no z-index) | **Done, not committed**, not yet looked at in a browser |
| D47 no-code checkout: API + website | **Done, not committed**; API tested (NoCodeCheckoutTest), website type-checked only |
| The marketplace in the app (plan step 5b, D46) | **First version done, not committed**: every screen written and tested end to end on the emulator (home, product, cart, checkout with no code, order KZ122026018 placed, Orders tab, Account, switching sides) |
| SMS, product video/TikTok links (rest of step 7) | Not started |
| Phone step 4 (money, riders, business, shops in the app) | Not started |

Nothing from this afternoon is committed. Checks at 14:20: Pest 230 SQLite + MySQL green, PHPStan 0, web and mobile tsc + eslint clean; the web e2e suite NOT run. Ask before committing (CLAUDE.md); last time the user said "yah man commit
and push". Run `composer test:mysql` before committing (the tables changed: 115 string columns widened, shop_sections
gained parent_id).

## Done this afternoon, not committed
### kheengz-laravel
- `app/Http/Controllers/Api/V1/ShopSaleProductController.php` (new): `GET shops/{shop}/sale-products?search=` (can:fulfil),
  the shop's Active products in `SaleProductResource` shape, 20 a page. Route in `routes/api.php` next to recorded-orders.
- `app/Services/RecordedOrders.php`: `paid_at` set with `forceFill` (it was silently dropped by `create()`: not fillable).
- `app/Providers/AppServiceProvider.php`: `Model::preventSilentlyDiscardingAttributes(! production)`. Full suite 228 green with it.
- D47 no-code checkout: `BuyerOrderController::place` takes `phone` when there is no `X-Buyer-Token`
  (Buyer::firstOrCreate by phone); `orderFor()` opens one order by token or by `X-Order-Key` (= the order's
  `checkout_id`, never exposed); used by show/pay/sandbox/cancel. `BuyerRateLimits::ORDER_KEY_HEADER`.
  `Checkout::place(..., bool $confirmed)`: buyer name/email/addresses updated only when confirmed.
- Tests: `tests/Feature/Orders/NoCodeCheckoutTest.php` (2), `RecordedOrdersTest` (+sale-products, paid_at checks),
  `CheckoutTest` (no phone -> 422 phone). Orders suite 42 green; PHPStan clean on changed files.
- Docs: `docs/orders.md` (no code to buy), `docs/catalogue.md` (D53).
### kheengz-nextjs
- `app/dashboard/orders/record/{page,loading,RecordSale}.tsx` (new) + "Record a sale" button on `OrdersList.tsx`
  (shop people only); `services/orders/orders-service.ts` (`getSaleProducts`, `recordSale`); types in `services/types/orders.ts`.
- `components/common/PhotoLightbox.tsx`: native `<dialog>` with `showModal()`, `onCancel` closes, still portalled to body.
- D47 on the web: `lib/storefront/buyer.ts` (`placedHere`, `rememberOrder`, key sent as `X-Order-Key`, `PlaceInput.phone`);
  `app/(market)/checkout/Checkout.tsx` (phone box instead of PhoneConfirm; `rememberOrder` after placing);
  `app/(market)/orders/[number]/OrderPage.tsx` (opens with the key); `app/(market)/orders/MyOrders.tsx`
  ("Placed on this phone" + the code for every order of a number); e2e `vendor-journey.spec.ts` updated (no code steps).
- Stock words: ProductsList "Available/Out of stock", ShopStock tabs "Low stock/Out of stock".
### kheengz-mobile
- `record.tsx` wording: "available" / "Out of stock" (no "free").
- Marketplace (in progress, see below).
### workspace / coding notes
- `docs/decisions.md`: D47 "Built" paragraph; `WORK-PLAN.md` step 7 progress; `docs/lessons.md` paid_at row.
- coding-notes: `reactnative-expo/android-emulator-without-android-studio.md` (new, full guide),
  `ai-agents/dev-pc-memory-and-servers.md` (emulator costs, incident, task row), readme index rows.

## The marketplace in the app: what exists and what is next
Design (D46/D47): one app, opens on the marketplace; tabs **Home, Categories, Cart, Orders, Account**; signed-in shop
people reach the shop side with **My shop** (Account tab) and come back with **Shop on Kheengz** (shop side More tab);
the app reopens on the side last used (`lastSide()`); signing in sets the side to "shop" (sign-in.tsx, verify-email.tsx).
Buyer data lives in its own `market.db` (never wiped by a shop sign-out).

Written (type-check NOT run yet):
- `src/market/types.ts`: storefront + buying shapes copied from the website.
- `src/market/store.ts`: `market.db` (kv, seen); `useMarketRead(key, read)`; cart (`cart`, `addToCart`,
  `setCartQuantity`, `removeFromCart`, `cartCount`); `placedHere`/`rememberOrder`/`orderKey`; `buyerDetails`/
  `saveBuyerDetails`; `lastSide`/`setSide`; buyer token in SecureStore (`buyerToken`, `setBuyerToken`).
- `src/market/api.ts`: `browse()` (fresh + kept copy offline), `market.{home,categories,category,search,shop,shopProducts,product}`,
  `buying.{places,quote,place,show,pay,sandbox,cancel,track,mine,startCode,confirmCode}` with X-Order-Key / X-Buyer-Token.
- `src/market/ui.tsx`: `Price`, `ProductTile`, `ProductGrid` (2/3 columns, Showing X of Y, skeletons), `ShopTile`,
  `OfflineLine`, `Heading`, `productHref`, `shopHref`.
- `src/app/_layout.tsx`: `(market)` screen first + `unstable_settings = { anchor: "(market)" }`.
- `src/app/(market)/_layout.tsx` (Stack, screen names listed) and `src/app/(market)/(tabs)/_layout.tsx` (tabs, cart badge,
  redirect to `/(app)/(tabs)` when signed in and last side is shop).
- Icons added: cart, categories, receipt, minus. Shop-side More: "Shop on Kheengz" row.

To write next (file names the Stack already declares):
1. `(market)/(tabs)/index.tsx`: search box -> `/search`, categories chips, New in grid, shops list (`market.home`).
2. `(market)/(tabs)/categories.tsx`: top categories (`market.categories`) -> `/category/[slug]`.
3. `(market)/(tabs)/cart.tsx`: lines grouped by shop, quantity +/-, remove, totals, Check out -> `/checkout`.
4. `(market)/(tabs)/orders.tsx`: "Placed on this phone" (`placedHere`), Track an order, confirm phone to see all (`buying.mine`).
5. `(market)/(tabs)/account.tsx`: My shop (signed in) / Sign in to your shop / Sell on Kheengz; light/dark; about.
6. `(market)/search.tsx`, `(market)/category/[slug].tsx` (children chips), `(market)/shop/[slug]/index.tsx` (look colours,
   banner, sections top-level chips, products via `shopProducts`), `(market)/shop/[slug]/section/[section].tsx` (trail + children),
   `(market)/shop/[slug]/product/[product].tsx` (photos with PhotoViewer, option chips -> variant, stock state, quantity,
   Add to cart, Buy now -> `/checkout?buy=<variant>:<qty>`).
7. `(market)/checkout.tsx`: name, phone (prefilled from `buyerDetails`), place search (`buying.places`), street, directions,
   per-shop fulfilment and payment from the quote, Mobile Money number, place (`checkout_id` = `ulid()`), `rememberOrder`,
   `saveBuyerDetails`, clear the cart lines, go to `/order/[number]?placed=1`.
8. `(market)/order/[number].tsx`: parts with steps, pay again / sandbox approve-decline while a prompt waits (poll 3 s),
   cancel a part, call the shop/rider. `(market)/track.tsx`: phone + number (`buying.track`).
9. `tsc` + `eslint src`, then test on the emulator (guide in coding notes); then docs (plan-mobile-app step 5b, README,
   CLAUDE.md of mobile, phone-app.md), then ask to commit.

Then: Phase 1 step 7 rest (SMS log, product video/TikTok links: tell the user before the API fields), phone step 4
(money, riders, business, shops), then Phase 2 (restaurants with add-ons D54, reviews, coupons...).

## How to test (this PC has 16 GB; read coding notes `ai-agents/dev-pc-memory-and-servers.md` first)
- PC Wi-Fi address is now **192.168.1.16** (it was .5); the mobile `.env` was updated to .16.
- Emulator (no phone): coding notes `reactnative-expo/android-emulator-without-android-studio.md`. Short form: start lean
  headless (`-memory 1536 -skin 720x1600`), Expo Go 58 is installed on it, `adb reverse tcp:8081` and `tcp:8000`,
  API `php artisan serve --host=0.0.0.0 --port=8000`, Expo with `$env:EXPO_PUBLIC_API_URL='http://localhost:8000/api'`
  and `--localhost`, open `exp://localhost:8081`. Sign in by typing the seed password one character at a time
  (read inside the script, never printed).
- Website: API on 0.0.0.0 (127.0.0.1 alone does not work), `npm run dev`, Chrome; demo shop id `01m9gwarjn225zk9h0fhmptk0w`,
  slug `demo`. Demo vendor `demo-vendor@kheengz.com`, password = `UsersTableSeeder::PASSWORD` (type it via script/SendKeys).
- Dev data changed today: a test walk-in KZ122026017-1 (2 Bucket with Lid 10 L Black, stock -2); 2 older recorded
  sales marked paid; test sections removed.

## Rules picked up today (also in memory / coding notes)
- Placeholders say what to type ("Enter the product name"), never sample names or numbers.
- `$table->string('x')` default length; limits are validation.
- No depth or count fixed in code: `config/catalogue.php`, screens read `can_hold_more`.
- Stock words everywhere: Available, On hand, Reserved; In stock, Low stock, Out of stock; (i) explains with the numbers.
- Installing official dev tools a test needs (Expo Go on the emulator) is part of "test it": say it, don't stop to ask.
- Close the user's apps (Chrome) only when they say so; stop only what you started.

## Update 14:20: the marketplace in the app works
All screens of the list above are written and tested on the emulator: home (categories, shops, New in), product (photo, options, stock,
Add to cart / Buy now), cart (badge, quantities), checkout (no code; collect + pay when collecting), order page after placing,
Orders tab ("Placed on this phone"), Account (My shop), the shop side got the order (3 waiting), and More > Shop on Kheengz
comes back; the app reopens on the side last used. Fixes made while testing: tab labels shrink to fit on 360-wide phones,
the shop tile shows its type, the cart line total moved under the name, the checkout footer only total + button.
Dev data added: order KZ122026018 (Test Buyer, 0772000111, Vacuum Flask Red, collect).
Not yet in the app: a category's filters and sort, shop search, saved places of a confirmed phone, pull-to-refresh on
the order page. Next after committing: Phase 1 step 7 rest (SMS log, video/TikTok links), phone step 4, Phase 2.