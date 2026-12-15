# Plan: the phone app, a whole business without the web, offline first (D45)

Started 14 Dec 2026. The app is `kheengz-mobile` (React Native with Expo, D9). The decision is D45 in
[decisions.md](decisions.md); this is how it is built and in what order. §2 is a proposal until bloodykheeng agrees
it.

## 1. What a vendor can do in the app (parity with the web)

| Area | Screens | Web page it matches |
| --- | --- | --- |
| Getting in | Sign in (email, phone or username; show or hide the password), Sell on Kheengz (apply), confirm the email by code, forgot password (code by email or SMS, new password) | `/login`, `/sell`, `/forgot-password` |
| Home | Needs you now, figures for a period and a shop, charts (D44) | `/dashboard` |
| Orders | One list with status tabs and counts, each tab explained; an order with its buyer, items, delivery, map and the moves allowed; call or WhatsApp the buyer; rider chosen from the shop's riders | `/dashboard/orders` |
| Products | Each shop's products, searched; the editor (details, options and variants, price breaks, photos from the camera or gallery); publish, hide | `/dashboard/shops/[id]/products`, `/dashboard/products/[id]` |
| Stock | Levels per variant and location, low and out; receive, count, damaged, returned, moved; history | `/dashboard/shops/[id]/stock` |
| Money | Balance, ledger, payouts, pay out, debt and paying it, payment methods | `/dashboard/shops/[id]/money` |
| More | My business (details, papers, team, payout numbers), shops (details, look, delivery, sections, share link), riders, notifications, profile, devices signed in, sign out | `/dashboard/vendor`, `/dashboard/shops/[id]`, `/dashboard/riders` |
| Buyers (D46) | The marketplace as on the website: home, categories, search, each shop in its own look, products, cart, Buy now, checkout with the phone code, My orders, Track | `/`, `/shop/[shop]`, `/cart`, `/checkout`, `/orders`, `/track` |
| Everyone | Notifications (the bell), light / dark / as the phone, the app's own dialogs and skeletons | the dashboard's bell, the theme switch |
| Later | Counter sales and orders a shop takes itself (step 2, next), barcode scanning, push alerts, product video | |

The bottom bar: **Home, Orders, Products, Money, More**. Each tab has its own stack, so a deep page keeps its tab lit
(coding notes, navigation §5).

## 2. Offline, feature by feature (agreed 14 Dec 2026)

From the coding notes' three buckets (`ai-agents/offline-and-online-explaining-to-clients.md` §3).

| Work | Bucket | Why |
| --- | --- | --- |
| Reading orders, products, stock, riders, the shop's settings, the last money figures | **Offline** | The phone keeps its own shops' data; figures say "as of 2:10 PM" |
| Adding or editing a product, its variants and prices; photos | **Offline** | One shop edits its own products; photos wait on the phone and upload when online |
| Adding or editing a rider | **Offline** | Only this vendor uses them |
| Moving an order (confirm, pack, out with a rider, delivered, came back) | **Offline, confirmed by Kheengz** | The buyer may have cancelled, or the 24 hours run out, while the phone was offline; it shows Waiting, then Accepted or Refused with the reason |
| **Recording a sale or an order the shop took itself** (step 7: walk-in counter sales, and orders by phone call or WhatsApp, to deliver or to collect), paid in cash now, cash on delivery, or Mobile Money sent straight to the shop | **Offline, confirmed by Kheengz** | bloodykheeng, 14 Dec 2026: "pay on delivery does not need the network; orders made off the app, someone can record them too". No gateway is involved, so nothing needs the network: the phone gives the number (device prefix), holds the stock at once, and Kheengz checks it on arrival (stock still there). Moving it on and "delivered, cash collected" work offline too. Commission: charged on orders by phone call or WhatsApp like any order, owed as on pay on delivery when paid in cash or to the shop (settled 14 Dec 2026); walk-in counter sales none (D27) |
| Stock received, counted, damaged, returned, moved | **Offline, confirmed by Kheengz** | Stock is movements, never a balance edited on the phone (D37) |
| Publishing a product, submitting a shop for review | **Offline, confirmed by Kheengz** | Kheengz's rules decide (on sale, review) |
| Paying out, paying a debt, payment methods, payout numbers (name lookup) | **Online only** | A gateway or Kheengz must answer at once |
| Sign up, confirm the email, forgot password, first sign-in on a phone | **Online only** | The server checks the person |
| **Places on the phone**: the shop's delivery areas, the places above them (district, region) and every place used recently on an order | **Offline** | bloodykheeng, 14 Dec 2026: "someone can record his frequently used places, they be on the phone, so when offline they can easily be used". Picking an area for an order, or editing the fee of an area the shop already serves, works offline |
| Searching all 84,572 places for a new one; a shop's look (the preview) | **Online only** | They live on the server; a place found once stays on the phone after that |

## 3. How it works

- **The phone's database:** `expo-sqlite`, the shop's own rows only. Encrypted with SQLCipher in the development
  and store builds (Expo Go cannot load it, so Expo Go is for test data only), the key in the phone's secure store.
- **Ids made on the phone:** ULIDs, like every Kheengz table, so a record created offline keeps its id on the
  server; every save is "insert or update by id".
- **The outbox:** every offline change is a row (what, the record, an idempotency key); sent in order when online;
  the API answers the same way to the same key twice, so a retry never doubles.
- **The pull:** one "what changed since" probe (`server_time` is the cursor, never the phone's clock), then pages of
  2,000 by `(updated_at, id)` per table, tombstones for deletes, each page saved in one transaction.
- **Live:** Reverb says "your shop changed" and the app syncs; a slow safety poll when Reverb is unreachable; push
  alerts in the development build.
- **Four times on every record made or changed on the phone** (bloodykheeng, 14 Dec 2026; coding notes
  `flutter/flutter-offline-desktop-and-mobile.md` §3.6), all UTC on the wire, shown in the phone's own time:
  `created_at` (when it happened on the phone; the API keeps it, so a sale made at 8 AM and sent at 3 PM still
  reads 8 AM), `edited_at` (the last edit on a phone; "newest edit wins" compares these), `synced_at` (when it first
  reached Kheengz, and from which device), `updated_at` (Kheengz's last change, the pull cursor). Screens say
  "Recorded 8:12 AM · Sent 3:05 PM", or "Not sent yet". Reports count by `created_at` (the event's own time). A
  phone time in the future is clamped to the server's and logged, never refused. On the API: nullable
  `edited_at` and `synced_at` (and `device_id`) on every table the phone writes, added before the phone sends them.
- **Who may use the app is decided before anything downloads.** The sign-in answers for the app: a vendor owner or
  staff member gets a token; anyone else (Kheengz's own Admin and Staff, an account with no vendor) is refused with
  "This app is for shops. Kheengz's back office is on the web at ...", and no token, so nothing downloads. Every
  screen that stops a signed-in person (refused, suspended vendor, removed from the team, app too old) has **Sign
  out** and **Sign in as someone else**; never a screen with only a sentence (Letshego and MRDRS, 14 Dec 2026,
  coding notes `project-inbox/`).
- **What the phone keeps, for scale:** open orders and the last 90 days of the rest (a shop selling for years must not
  fill the phone or make its first download slow); older orders open from Kheengz when asked (online). The same for
  other growing kinds as they join. Every list on the phone loads 20 at a time and says how many of how many.
- **The first sign-in on a phone** downloads the shop's data on the sign-in screen with a real percentage, and
  resumes after a dropped connection.
- **Always visible:** the sync line (All sent / N waiting / Offline since ...), a wrong-clock banner over 5 minutes,
  devices signed in listed and revocable from the web and the app.
- **Staying signed in offline:** the token and the profile stay on the phone; only the API refusing the token (401)
  signs out, never a missing network.

## 4. Order of work

1. **Foundation** (done 14 Dec 2026, kheengz-mobile 665d7ca; the API's shop-app sign-in and order counts): form fields with errors under them and red borders, show or hide the password,
   Sell on Kheengz with the email code, forgot password, the bottom bar, the orders tabs explained, the session kept
   offline.
2. **Sync engine with orders** (done 14 Dec 2026): the API's sync endpoints (SyncKinds, copied from Letshego) and moves
   sent once with the phone's id and time (`moved_at`); the app's database, outbox, first download and sync line;
   orders read and moved offline. Then (14 Dec 2026, D49): sales the shop records itself (walk-ins, phone calls, WhatsApp),
   offline, with the products downloaded to the phone; tested on the phone (a walk-in, a phone order offline with a step
   on it, both reaching Kheengz).
3. **Products and stock** offline, photos queued. **Done 15 Dec 2026** (tested on the phone, D50, D51): the Products tab
   (All, Low stock, Out of stock; filters by status, category, section and shop; Add product); a product's stock with
   Add stock (a delivery, a return), Count, Damaged and Move, sent once with the phone's id and time
   (`stock_movements.recorded_at`, `device`); photos from the camera or gallery, made smaller, sent by themselves with
   their progress, full screen with zoom, made the cover or removed; adding and editing a whole product in three steps
   (Basics, Details, Prices with options and bulk prices), offline with the phone's id; put on sale, hide, delete a
   draft. Sync shows quietly, as in WhatsApp (D50).
4. **Money, riders, the business and shops.**
5. **Counter sales** (Phase 1 step 7) offline.
5b. **The marketplace for buyers (D46):** home, categories, search, shops in their own look, products, cart, Buy now,
   checkout with the phone code, My orders, Track; the app opens here, Sell on Kheengz / My shop lead to the shop side.
   **First version done 15 Dec 2026** (tested on the emulator, end to end): tabs Home, Categories, Cart, Orders,
   Account (`src/app/(market)/`, `src/market/`); a shop in its colour with its top sections, a section with its trail and
   the sections inside (D53), products with photos full screen, options, stock, Add to cart and Buy now; checkout with
   **no code** (D47: name and phone, place search, each shop's delivery or collection and payment from the quote, Mobile
   Money with the test approve / decline); the order page (pay again, cancel, call the shop or rider); tracking; "Placed
   on this phone" and every order of a number after a code. Pages seen open offline (kept copy, said once); the cart,
   orders placed here and the buyer's details live in `market.db`, never wiped by a shop sign-out. The app reopens on the
   side last used; signing in goes to the shop side; **Shop on Kheengz** (More) comes back. Still to add: a category's
   filters, sort, shop search, saved places from a confirmed phone.
6. **Development build:** SQLCipher, push alerts, barcode scanning, **Continue with Google** (needs
   bloodykheeng's EAS login).

## 4b. Sign in with Google and other providers (to build; bloodykheeng, 14 Dec 2026: "make people's life easier")

Copied from Letshego, which has it on the web and the phone: `POST auth/social-login` takes the ID token Google gave
the app, the API checks it with Google (`App\Services\GoogleIdToken`), matches the linked Google account first, then
the account with that verified email, links it, and issues the token; **existing accounts only** on sign-in ("No
Kheengz account uses this Google address"), and **Sell on Kheengz** may start from Google (name and email filled,
the email already confirmed). Web: Google's button; phone: `@react-native-google-signin/google-signin`, which needs
the development build (not Expo Go). Apple sign-in is required by the App Store once Google is offered on iPhone.
Buyers keep the phone code (no passwords, D40).

## 5. Expo Go and SDK 59

Expo Go's next store release will open only SDK 59 projects (its banner, 14 Dec 2026). The app is on SDK 58, the
current stable; 59 is still a preview (`expo@next` 59.0.1). Until the upgrade: turn off automatic updates for Expo Go
on the test phones. Upgrade to SDK 59 as soon as it is the stable release (`npx expo install expo@^59 --fix`, then
the upgrade notes).
