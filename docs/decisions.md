# Decisions

What has been settled, newest last. Each entry: the decision, why (bloodykheeng's words in quotes), and where the
detail lives. Once settled, a point is closed unless bloodykheeng reopens it.

---

## 2026-11-15

### D1. The platform is called Kheengz
- **Decision:** the platform's name is **Kheengz** (plural). Repos and folders use `kheengz-*`.
- **Why:** "i prefer plural kheengz" ... "kheengz mart but kheengz is better".
- **Open:** `kheengz.com` was registered on 30 Sep 2026; confirm it is bloodykheeng's. Free on 15 Nov 2026:
  `kheengz.shop`, `.store`, `.africa`, `.app`, `.co`, `.io` (`docs/brainstorm/names-and-domains.md`).

### D2. One codebase; a single vendor shop is a marketplace with one vendor
- **Decision:** every installation has vendors. Single vendor = one vendor, vendor screens hidden. Marketplace =
  vendor sign-up switched on. No second product, no migration between them.
- **Why:** "a reusable software that i can sell ... as a single vendor shop or a multi vendor".
- **Detail:** `docs/brainstorm/product-and-checkout.md` §1.

### D3. ~~Each vendor collects their own money~~ (replaced the same day by D12)
- **Decision:** buyers pay the vendor directly (the vendor's own MarzPay account for Mobile Money and card, the
  vendor's boda rider for pay on delivery). The marketplace never holds vendors' money. Each delivered vendor order
  **adds the commission the vendor owes** to that vendor's commission account (a ledger); the vendor pays it to the
  marketplace's MarzPay account through a Mobile Money prompt from their dashboard.
- **Why:** "each vendor collects and we get commission or a percent". It also fits pay on delivery: the cash is in
  the vendor's hand anyway. MarzPay has no split payments or vendor sub-wallets (`docs/marzpay.md` §6), so a
  marketplace-collects model would mean holding everyone's money and paying a disbursement fee on every payout.
- **Consequence:** a vendor without a connected MarzPay account can still sell with pay on delivery.
- **Still to settle:** how often commission is due (weekly or monthly statement) and what happens when it is
  overdue (my proposal: a credit limit per vendor; past it, their products stop showing until they pay).

### D4. Commission: a percentage plus an optional fixed fee (delegated, from Bagisto and CS-Cart; refined by D13)
- **Decision:** the marketplace sets a default **percentage** and an optional **fixed fee per vendor order**; any
  vendor can have their own rate instead (Bagisto: global rate + per-seller override; CS-Cart: percent + fixed fee
  per vendor plan). Worked out on the **items' total, not the delivery fee** (delivery is the boda's). Paid online: taken
  from the payout at once (D22). Pay on delivery: owed when the order is **Delivered** (D14). A cancelled or
  returned order gets its commission back.
  Vendor plans with a monthly fee (CS-Cart) come in Phase 2.
- **Why:** "commission or a percent ... get idea from best market places like bagisto or cscart".

### D5. Stock is kept per location (delegated, from Bagisto and CS-Cart)
- **Decision:** quantity is held per variant **per location** (a vendor's shop, store room or warehouse). Each
  vendor gets one location when created; more can be added. "In stock" on the storefront is the sum.
- **Why:** "per location ... I don't know what's best but get idea from best market places". Bagisto has
  inventory sources in its free core; CS-Cart sells multi-warehouse stock as a feature. Adding it later would mean
  moving every stock figure.

### D6. MarzPay is the payment provider
- **Decision:** payments go through **MarzPay** (Mobile Money MTN/Airtel, card; payouts to Mobile Money and banks).
  bloodykheeng's business account was switched to live on 15 Nov 2026. Provider calls only in `app/Payments`
  behind a `PaymentGateway` interface (GiftNest's design), so another provider is one class.
  We write our own thin client against MarzPay's OpenAPI spec; their PHP SDK (one release, one contributor)
  is a reference only.
- **Why:** "i registered to marz pay and they even have bank etc ... we shall be using it".
- **Detail:** `docs/marzpay.md`.

### D7. Delivery for the MVP: the vendor's own boda riders
- **Decision:** each vendor sets their delivery areas and fees and their pickup address. When dispatching, the
  vendor records the rider (name, phone; saved riders are reused). The buyer gets an SMS with the rider's number.
  Pay on delivery cash goes to the rider for the vendor. No rider accounts or rider app in the MVP.
- **Why:** Fahim "sells plastics, he usually gives to boda and they deliver".

### D8. Palette: Royal (emerald and gold), provisional
- **Decision:** the platform uses **Royal** unless bloodykheeng picks another; Cobalt Market and Busuuti become
  preset storefront themes. Board: https://claude.ai/artifact/42W2wUoNb5fPoWPtgH2ivx
- **Why:** proposed 15 Nov 2026, not objected to. Reopen freely.

### D9. Workspace
- **Decision:** `fahim/kheengz-workspace` (its own repo) holding `kheengz-laravel` and `kheengz-nextjs` (each its
  own repo, git-ignored by the workspace); `kheengz-mobile` (Expo) in Phase 3. Installed with the official
  installers on 15 Nov 2026. The foundation comes from GiftNest.
- **Git:** GitHub `bloodykheeng/kheengz-workspace`, `kheengz-laravel`, `kheengz-nextjs` (created by bloodykheeng),
  branch `main` (bloodykheeng's own product, as Elevate Pesa's workspace; `farouk` is for client repos).
- **The phone app, confirmed (14 Dec 2026): React Native with Expo**, not Flutter. Buyers keep the website as
  their door (links from WhatsApp and TikTok open it; it is to be installable); the app is first for vendors and
  their riders (order alerts, counter sales that survive a dropped network, barcode scanning, photos and video),
  buyers' screens after. **Why:** bloodykheeng: "faster to test ... without needing to always first build APKs":
  Expo Go runs it from a QR code with live reload, EAS Update ships JavaScript fixes to installed phones without a
  Play Store round, and it is TypeScript like the web app (API types, zod, TanStack Query and the formatters
  reused). Flutter's lessons (offline sync, the encrypted device database, Reverb, push) carry over through
  expo-sqlite with SQLCipher, expo-notifications and the Reverb client.

### D10. Firebase: one project per environment
- **Decision:** development uses Firebase project `kheengz-dev`, production `kheengz-6f97b`, both under
  bloodykheeng's Google account. The service account goes in the API's `FIREBASE_*` lines read through
  `config/services.php` (Alpha's pattern); the web config in `NEXT_PUBLIC_FIREBASE_*`. Secrets never in git:
  dev in the git-ignored env files, production in `fahim/deployment/`. Both keys validated on 15 Nov 2026.
- **Why:** "i've created ... firebase ... set them in well for dev and prod".
- **Detail:** `kheengz-laravel/docs/environment-setup.md`.

### D11. PrimeReact stays on 10 for now (a held-back major)
- **Decision:** `primereact@10` and `primeicons@7`, not the newest 11 / 8.
- **Why:** PrimeReact 11 (May 2026) ships no CSS and drops about a third of v10's modules (117 to 80);
  moving needs hand work on every screen. The GiftNest dashboard foundation we copy, and the coding notes on
  PrimeReact traps, are all v10. Revisit as one planned move across all projects, not inside the MVP.
- Every other package took its latest major (Firebase 13, `@hookform/resolvers` 7, Pest 5, Spatie permission 8).
- **npm audit (15 Nov 2026):** the remaining findings are `minimatch` under ESLint (dev only) and `@grpc/grpc-js`
  under Firebase's Firestore module (not used; the advisories concern gRPC servers). Their fixes need breaking
  `--force` upgrades; revisit when Firebase or ESLint update them.

### D12. Kheengz collects online payments and pays vendors out (replaces D3)
- **Decision:** the payment accounts are **Kheengz's**, not the vendors'. Buyers pay online into Kheengz's
  gateway account; each vendor only gives a **payout destination**: a Mobile Money number or a bank account
  (validated with MarzPay's bank lookup before it is saved). Kheengz pays the vendor's share out through MarzPay
  (`send-money` / `bank-transfer`), keeping its commission and fees. Pay on delivery stays with the vendor's boda,
  and that commission becomes a debt the vendor pays (D14).
- **Why:** "making vendors need to have MarzPay is vague, it's me who will have MarzPay, other people will just
  provide their mobile money numbers or banks where money will go direct ... that's more smooth".
- **Consequences:**
  - **Each gateway pays out from its own takings**: Mobile Money payouts through MarzPay (`send-money`) or OlyCash
    (`/money/pay`), from whichever wallet holds the vendor's money; **bank payouts through MarzPay**, because
    OlyCash needs every bank payee added by hand in its admin first. MarzPay and OlyCash "work hand in hand"
    (bloodykheeng): if one wallet runs short, the other covers. The dashboard shows each wallet's balance against
    what is owed to vendors. Detail: `docs/olycash.md`, `docs/marzpay.md`.
  - Kheengz now holds buyers' money until it is paid out: a ledger per vendor (GiftNest's `transactions`), every
    payout a row, reconciled against MarzPay's `GET /transactions`.
- **When:** right away, after each payment (settled in D22).

### D13. Fees: a commission on each sale, plus service fees (refines D4)
- **Decision:** Kheengz deducts a **percentage of each sale** plus optional **service fees**. Per-vendor rates
  override the default (D4). The figures are set in D23.
- **Why:** "we shall deduct a percentage on transactions ie 0.g% also things like service fees etc".
- **Gateway fee:** taken from the vendor's payout (settled in D22).

### D14. Pay on delivery: commission owed, products hidden when unpaid
- **Decision:** a vendor's pay-on-delivery sales (and any sale outside our gateways) add the commission to what
  they **owe**. Past a limit their products stop showing until they pay (Mobile Money prompt from their
  dashboard). Proposed on top: what a vendor owes is first taken from their next online payout, so vendors with
  online sales never fall behind.
- **Why:** "yah their products stop [showing] until they pay, those who do pay on delivery and are not using our
  payment gateways".

### D15. Two gateways, the buyer picks
- **Decision:** checkout offers **MarzPay** and **OlyCash** (whichever the Admin has switched on), the buyer picks.
  Card only through MarzPay. Both behind `PaymentGateway`; outcomes only through the locked, idempotent
  `PaymentService` (GiftNest).
- **Why:** "we are using both payments OlyCash or MarzPay so it will be up to the buyer to go with what they want".

### D16. First launch: the Kheengz marketplace, Fahim's Home Nest as the first vendor
- **Decision:** the first deployment is the **Kheengz marketplace** on `kheengz.com` (bloodykheeng's; set up at
  deployment, last). Fahim's shop **Home Nest** is vendor number one.
- **Why:** "Fahim will be the first vendor, his shop is Home Nest ... domain will be kheengz.com, done last".

### D17. Wholesale and walk-in customers
- **Decision:** a variant can have **quantity price breaks** (e.g. 1 to 11 at one price, 12 and more cheaper; a
  dozen or a bale as a unit). A **counter sale** screen in the vendor dashboard records walk-in sales (settled in
  D27).
- **Why:** "Fahim does wholesale but also walk-ins ... people who come at the shop and buy one by one".

### D18. Web push is optional
- **Decision:** no VAPID keys for now; push notifications in the browser are not needed for the MVP. SMS and
  in-app notifications carry the messages.
- **Why:** "web push keys are optional, they're not needed".

### D19. Shops are customisable and shaped by their type (top priority)
- **Decision:** every shop has its own look and its own address, and a **shop type** (Household & plastics,
  Hardware, Fresh produce, Fashion, General...) that changes how products are described, sold and laid out, not
  only the colours. Vendors choose and arrange (brand, template, homepage sections); they never write code.
- **Why:** "the shops should be customizable so that they all don't look the same ... a hardware shop shouldn't be
  like a vegetable shop ... give all those priorities for our app to be very competitive".
- **Detail and proposals (types, levels, guardrails, phasing):** `docs/plan-shop-identity-and-marketing.md`.

### D20. Products can have video
- **Decision:** vendors upload product videos (processed by us into light MP4s with a poster, played on tap) and
  can show their existing TikToks on a product.
- **Why:** "allow video uploads of products".
- **Detail:** plan §4 (limits proposed: 90 seconds, 150 MB, 4 per product; to confirm).

### D21. Marketing and sharing are built in
- **Decision:** sharing to WhatsApp, TikTok, Facebook, Instagram and others from every product and shop, with link
  previews, status/story cards and links that report where orders came from; promo videos, catalogue feeds and
  resellers follow (plan §5, §7). Posting straight to TikTok waits for TikTok's audit of our app.
- **Why:** "also marketing sharing to TikTok etc, we need to be able to think outside the box".

### D22. Payouts go out right away; every fee comes from the vendor's share
- **Decision:** as soon as a buyer's online payment succeeds, Kheengz pays the vendor's share out automatically,
  no holding and no daily batch. The vendor's payout for a vendor order is:

  `order total (items + delivery) − gateway fee − Kheengz commission (on items) − service fees − payout fee
  − anything the vendor owes (D14)`

  Example: basins UGX 45,000 + delivery 5,000 paid by MarzPay Mobile Money; gateway 3% = 1,500; commission at
  0.5% of 45,000 = 225; payout fee 1,000 → **UGX 47,275** to the vendor's number. Each payout lists these lines for
  the vendor.
- **Why:** "take it from vendor, correct" and "payouts automatic ... fast, right away, why would you need to hold
  someone's money ... it's his shop, they need to feel a similar experience as having a physical shop".
- **What follows:**
  - Paid from the wallet that collected the money (MarzPay or OlyCash, Mobile Money); bank accounts through
    MarzPay. MarzPay allows only one bank transfer pending at a time, so bank payouts queue one after another and
    can take a little longer than Mobile Money.
  - A payout that fails (wrong number, provider down) is retried; the vendor is told and the money shows as due to
    them until it lands. No payout is ever sent twice (locked and idempotent, like payments).
  - A refund after the money went out becomes what the vendor owes, recovered from their next payouts, and past
    the limit their products hide until it is paid (D14).
  - Minimums: MarzPay pays out from UGX 500 to Mobile Money and UGX 2,500 to banks.

### D23. Commission 3% by default; no listing or monthly fees at launch (delegated, from the market)
- **Decision:**
  - **Commission: 3% of the items' total** by default (not on delivery), with a per-vendor rate (D4). bloodykheeng
    can give founding vendors their own rate, Fahim's Home Nest included (0.5% if he wants it for him).
  - **Service fee: a fixed amount per vendor order, UGX 0 at launch**, which the Admin can switch on later.
  - **No listing fees and no monthly fees** at launch; vendor plans with a monthly fee come in Phase 2 (CS-Cart).
- **Why:** "something like 0.5 but you can search online and see what's suitable and we go with that". What
  the market charges (15 Nov 2026): Jumia Uganda 5% to 20% by category (fashion 20% plus UGX 2,000 an order,
  paid out later); Kilimall 5% to 15%, paid monthly; Etsy 6.5%; Amazon 8% to 15%. 0.5% of a UGX 50,000 order is
  UGX 250, less than the SMS, storage and server time that order costs us. 3% keeps Kheengz alive and still far
  below Jumia and Kilimall. With MarzPay's 3% and a payout fee, an online sale costs the vendor about 6% to 8% in
  all, paid out **at once** (D22) instead of monthly; a pay-on-delivery sale costs just the 3%.
- **Sources:** [Jumia Uganda vendor hub](https://vendorhub.jumia.ug/?p=9543),
  [Jumia 2026 cost table](https://vendor.jumia.com/?p=1128),
  [DHL Kenya on marketplace commissions](https://www.dhl.com/discover/en-ke/e-commerce-advice/e-commerce-best-practice/when-is-it-time-for-your-own-online-store-),
  [Marketplace fees compared 2026](https://sellerprofit.pages.dev/blog/marketplace-fees-compared-2026) (third-party).

### D24. The first shop types (delegated, from what sells in Uganda)
- **Decision:** Phase 1 ships six: **Household & home** (plastics, kitchen, appliances: Home Nest),
  **Electronics & phones**, **Groceries & fresh produce**, **Fashion & beauty**, **Hardware & building**, and
  **General** for anything else.
- **Why:** "you can search online" for the first shop types. Electronics is the largest online category in
  Uganda (about 23% of e-commerce revenue, ECDB), so it moves up from Phase 2; Jumia Uganda's biggest campaigns lead
  with smartphones, home appliances, groceries and fashion; hardware was named by bloodykheeng.
- **Sources:** [ECDB: e-commerce in Uganda](https://ecdb.com/resources/sample-data/market/ug/all),
  [Jumia Black Friday 2025 (AllAfrica)](https://allafrica.com/stories/202510310481.html).

### D25. Product videos: limited by size, not length
- **Decision:** no limit on seconds. Each video up to **300 MB**, up to 4 per product. Uploads go **straight to
  storage in parts that resume** after a dropped connection (not through PHP's upload limit), then we make the
  light versions (D20). The size is one config value, so it can be raised.
- **Why:** "let's not limit seconds but MBs". 300 MB is a few minutes of phone video at 1080p.

### D26. Single vendor edition: its own domain, two roles
- **Decision:**
  - **Marketplace:** each vendor's shop at `<shop>.kheengz.com` (own domain later, D19).
  - **Single vendor edition:** no subdomains. The shop is the whole site on the owner's domain, whether we host it
    or they host the software themselves.
  - **Roles, single vendor:** two. **Admin** (the owner: everything, settings and money included) and **Staff**
    (products, stock, orders, counter sales; no settings, payouts or staff). Under the hood the Admin is also the
    one vendor's Owner (D2).
  - **Roles, marketplace:** Admin (Kheengz), Vendor Owner and Vendor Staff (per vendor, `vendor_users`). Buyers
    need no account. Riders come later.
- **Why:** "if it's single vendor then no subdomain needed, cause sometimes one may need to host it themselves or
  buy the software ... for single vendor you put there like 2 roles".

### D27. Counter sales for walk-in customers
- **Decision:** a vendor records an in-shop sale from a counter screen: pick products (scan or search), quantity,
  paid by cash, Mobile Money to their own number, or a Mobile Money prompt through our gateway. Stock comes off
  that shop's location, a receipt prints or goes by SMS. **No commission** (Kheengz did not bring that buyer); a
  prompt through our gateway still carries the gateway fee (D22).
- **Why:** "yah let Fahim be able to record in-shop sales too".

### D28. When an unpaid balance hides a vendor's products
- **Decision:** a vendor's products stop showing when what they owe (commission on pay-on-delivery sales, refunds
  after payout) passes **UGX 50,000**, or when **any amount has been unpaid for 14 days**. Both limits can be set
  per shop, and only the shop that owes is hidden (D31). Products show again as soon as the balance is paid; the vendor is warned by SMS and in the
  dashboard before it happens.
- **Why:** "I go with your suggestion" (UGX 50,000, or any amount left unpaid for 14 days, adjustable per vendor).

### D29. Record where visitors come from
- **Decision:** every audit entry records the IP, country, region, city, coordinates, device, platform and
  browser (the foundation, from GiftNest). Each **order** and vendor sign-up will also store the buyer's IP,
  country, region, city, device, platform, browser and **how they arrived** (share-link source, referrer) as
  plain columns, so reports count sales by place and by source. Places come from **DB-IP City Lite**, a database
  file read on our own server: free with no account or key, no rate limit, no IP sent to a third party,
  commercial use allowed (CC BY 4.0) with a link to DB-IP on pages that show places. Refreshed monthly by the
  scheduler. Not ip-api.com (the package's default and Alpha's: free tier non-commercial, 45 lookups a minute,
  plain HTTP). Not MaxMind GeoLite (first choice, dropped the same day after bloodykheeng checked MaxMind's
  site: free terms cover a company's internal use only, and showing places to vendors needs the USD 10,000 a
  year commercial licence).
- **Why:** "there are things we need to record on our clients, i.e. country, regions, IP etc".
- **To do once per server:** `php artisan location:update` (about a minute, 120 MB), then the scheduler keeps it fresh.
- **Detail:** `kheengz-laravel/docs/visitor-origin.md`.

### D30. The web app: static pages, the session read in the browser
- **Decision:** keep Next 16.4's Cache Components (on from `create-next-app`): every page, storefront and
  dashboard, is prerendered into a static shell that opens at once. The server never reads the session
  cookies; `proxy.ts` guards `/dashboard` from them before render, and the dashboard reads the session and
  the theme in the browser behind a loading cover. Only `/dashboard` needs a session: every other path is the
  storefront, open to all (an unknown path shows Page not found, never a seller's sign-in). PrimeReact's
  theme loads only on dashboard and sign-in pages, inside a CSS cascade layer, so storefront pages never
  download it.
- **Why:** buyers are on phones and mobile data, so storefront pages must load from the shell; reading the
  session on the server (GiftNest's way) would make every page wait on the request, and Next would refuse
  instant navigation into the dashboard. Nothing on a dashboard page needs the server to know the user: the
  data is fetched in the browser and the API checks every request.
- **Detail:** `kheengz-nextjs/docs/sessions-and-cache-components.md`.

### D31. A vendor can run many shops; each shop is approved on its own
- **Decision:** a **vendor** (the person or business, verified once with their ID and payout account) can open
  several **shops**. Every shop goes to the Admin for review before it can sell, and the Admin can suspend one
  shop or the whole vendor. Payout destinations belong to the vendor; one whose name does not match the
  vendor's verified name waits for the Admin. Each shop page names the verified vendor and their other shops.
  Staff can be limited to some of the shops.
- **Debt is per shop:** only the shop that owes is hidden (D28); the vendor's other shops keep selling. The
  Admin sees what every shop owes and the vendor's total together, and a new shop's review shows what the
  vendor's other shops owe.
- **Why:** "a vendor can have many shops ... but each needs approval so that they don't just scam people".
  Etsy allows several shops per seller, judges each on its own, requires the others to be disclosed and bans
  duplicates; fraud guides tie every store to one verified owner and payout account. On debt: "we only hide
  what is owing ... like an arcade in Uganda where you have 3 shops, they don't close all at once, they only
  close the one they're demanding ... we can see all amounts from all ... let's be fair and real".

### D32. Categories: the marketplace's list for finding, the shop's own sections for organising (delegated, from research)
- **Decision:** two separate groupings. **Marketplace categories** are one tree the Admin keeps (with the
  attributes that power filters); every product sits in the most specific one, and a vendor can ask for a missing
  category from the product form. **Shop sections** are each shop's own groups with any names, a product in
  none, one or several, used for the shop's menu and homepage. Vendors can also give their own products any
  variant options (Size, Scent), not only the category's attributes.
- **Why:** "every shop [should] make its own ... you can't know what someone has, but maybe the admin can have
  theirs for filters and marketplace ... search online". Shopify (categories vs collections), Etsy (its category
  list plus up to 20 shop sections) and Jumia (its own category list) all keep both.

### D33. Stock held at ordering; the cart in the browser
- **Decision:** stock is held the moment an order is placed and released if payment fails, the order is cancelled
  or an online payment is not completed in time. The cart is kept in the buyer's browser in Phase 1; a server
  cart (for reminder SMS) comes in Phase 2.
- **Why:** "stock correct, cart correct".

### D34. Every payment method a shop allows is offered; checkout splits per shop when they differ
- **Decision:** the Admin switches gateways on for the platform; each shop switches on what it accepts (Mobile
  Money and card through our gateways, pay on delivery limited by area and order value if it wants). The product
  page and the cart show each shop's methods before checkout. When the shops in a cart differ, each shop's group
  gets its own choice: the online part is paid with one Mobile Money prompt for its total, the rest to each shop's
  rider, said plainly in the summary before confirming. One order number for all of it.
- **Why:** "show all available, we shouldn't limit people ... give provision for people to enable or disable".
  One cart cannot be both paid and unpaid, so either pay on delivery drops out of a mixed cart or the cart splits
  before payment (Mercur); splitting per shop keeps every method a shop allows.

### D35. New vendors: the Admin approves them once
- **Decision:** a vendor is approved once by the Admin (name, ID, phone, payout number checked); each of their
  shops is then reviewed on its own (D31), and an approved shop's products go live at once, which the Admin can
  hide.
- **Why:** "for new vendors you're right".

### D36. How the catalogue behaves (settled while building Phase 1 step 2)
- **Decision:**
  - **Attributes flow down the tree**: a category's products are described by its own attributes and its
    parents' (Colour on Household reaches Basins). A vendor's own option that is named like one of those
    List attributes ("colour") feeds its filter automatically, value by matching value.
  - **Units are one platform list** the Admin keeps; each shop type offers its own first (in code,
    `ShopType::suggestedUnits`), so a grocer sees kg and bunch before dozen.
  - **A product is a Draft until it is fit for sale**: a photo, an offered variant, its category's required
    details, a category that is on. Once it has been on sale it is **hidden, never deleted** (orders will
    point at it). Vendors manage products in any shop status but Rejected and Closed, including while the
    shop is reviewed or suspended.
  - **Kheengz can take a product down** (D35's "the Admin can hide"): off sale with a reason, the shop told,
    and the vendor cannot put it back until the Admin allows it again.
  - **Photos are ours**: re-encoded to WebP (1600 px and 480 px), turned upright, every byte of metadata
    stripped (a phone photo's GPS is often the vendor's home), at least 400 px, at most 10 per product. A
    pasted link is copied once, only from public addresses.
  - **Limits**: 3 options and 100 variants per product, 5 price breaks per variant. How deep categories and
    sections go and how many sections a shop has are set in `config/catalogue.php` since D53 (they were 4 levels
    and 30 sections).
- **Why:** filters must work across shops without forcing vendors into the Admin's words (D32); a buyer on
  mobile data should load small photos; nothing an order points at may vanish; "best practices, best user
  experience". Limits follow Shopify (3 options), Etsy (20 sections, here 30) and Jumia (8+ photos, 500 px).
  Detail: `kheengz-laravel/docs/catalogue.md`.

### D37. How stock behaves (settled while building Phase 1 step 3)
- **Decision:**
  - Stock is changed only through one service, each change a movement that keeps the figures after it;
    movements are never edited or deleted (a mistake is corrected by another movement).
  - Nothing goes below zero and holds never exceed what is on hand; holding an order's items is one locked,
    checked step, so the last item is sold once (D33).
  - A variant's stock can be **not counted** (made to order, fresh produce sold from what came in today):
    it is never held or refused.
  - Each variant can have a **low-stock line**; the shop is told in the bell when it falls to it and when it
    runs out.
  - What has stock history stays: a variant with movements is switched off rather than removed, a location
    that held stock is not deleted, a draft with stock on the shelf is counted to zero before it is deleted.
- **Why:** "stock correct" (D33): a vendor must be able to explain every figure, and an online order must never
  take an item already sold over the counter or to another buyer. Detail: `kheengz-laravel/docs/stock.md`.

### D38. How a shop's look and the storefront behave (settled while building Phase 1 step 4)
- **Decision:**
  - A shop's look is a logo, a banner, a main and an accent colour, a font pair (4), a corner style (3) and a
    tagline. Anything left empty falls back to its shop type's palette, so a new shop already looks finished.
  - The main colour must be readable on white (WCAG 4.5 to 1); a lighter one is refused with the ratio and a
    request for a darker shade. The accent is not checked: the storefront puts black or white text on it,
    whichever reads better.
  - The homepage is a list of blocks of fixed kinds (Hero, Shop sections, Products, Promo banner, Our story,
    Visit us, WhatsApp, Questions), at most 12, ordered with Up and Down. Hero, Visit us and WhatsApp appear
    once. A new shop starts with Hero, Shop by section, New in and Visit us. A block with nothing to show is left
    out of the page.
  - One rule decides what is on sale: an Active product, not taken down, in an Active shop of an Approved
    vendor (debt hiding joins with step 6). A shop not selling, a product not on sale and an unknown address
    are the same 404.
  - Buyers are told In stock, Few left (with how many) or Sold out, never the exact count above the low-stock
    line.
  - The vendor previews their shop's page as buyers will see it before it opens, from the same code.
- **Why:** D19 asks for shops that look like themselves without vendors writing code; fixed block kinds keep
  every page fast, safe and readable on a phone, and the contrast check keeps a vendor's colour from hiding
  prices. Detail: `kheengz-laravel/docs/storefront.md`.


### D39. Storefront pages: cached until the API says they changed, and real 404s (7 Dec 2026)
- **Decision:**
  - Storefront pages are cached on the Next server and refreshed **when the API says they changed**: once a change
    buyers see is committed, the API posts the shop's tags to the web app, which marks those pages stale
    (`revalidateTag(tag, "max")`: the next visitor gets the old page once while the new one is built). A timed
    refresh of 15 minutes stays as the fallback for a call that never arrived.
  - A shop's homepage and a product page are **static pages built at their first visit**, so an address with no
    shop or product answers a real **404**, not a 200 marked `noindex`. Lists that take sort and page from the
    address (categories, search, a shop's sections) still stream and answer an unknown name with the not-found page
    and `noindex`.
  - Next.js is on **16.5.0**; the security release announced for 15 Dec 2026 is taken when it ships.
- **Why:** bloodykheeng asked for the industry's standard for shop pages. It is the same in Next's own guides,
  Vercel Commerce (Shopify webhooks to `revalidateTag`) and the Platforms starter: cache long, refresh from the
  source of the data, keep a timed fallback, and answer a missing page 404 before anything streams (Next's
  streaming guide: the status leaves with the first byte). Checkout still checks prices and stock on the API, so
  a cached page can never sell what is gone. Detail: kheengz-nextjs `docs/storefront.md` and kheengz-laravel
  `docs/storefront.md`, "Fresh after a change".

### D40. Orders: the buyer's phone confirmed once, one list of areas, 24 hours to confirm (7 Dec 2026)
- **Decision:**
  - Before the **first order from a phone**, the buyer enters a 6-digit code sent to it by SMS; that browser is then
    trusted for 90 days. The confirmed phone is what tracking and the account offered later rely on.
  - **Kheengz keeps one list of delivery areas** (the Admin's, seeded with Kampala's divisions and suburbs, then
    towns). Each shop ticks the areas it delivers to, with its fee, usual time, and whether pay on delivery is
    allowed there and up to what order value. The buyer picks one area at checkout and every shop in the cart
    prices it.
  - **A shop has 24 hours to confirm its part of an order.** It is reminded at 2 hours; unconfirmed at 24, that
    part is cancelled, its stock released and the buyer told by SMS. The buyer can cancel a part until the shop
    confirms it.
  - Step 5 takes **pay on delivery**; Mobile Money and card arrive with step 6 (D34's split per shop then applies).
- **Why:** bloodykheeng chose each on 7 Dec 2026 from the options researched: a code at checkout is what
  Shopify and WooCommerce pay-on-delivery tools use against fake and prank orders (a boda riding to nobody); free
  area names per shop never match across a cart; 24 hours is Best Buy's rule for sellers (Vinterior gives 72,
  Amazon lets the buyer cancel until it ships).

### D41. How money moves (settled while building Phase 1 step 6, 10 Dec 2026; delegated)
- **Decision:**
  - **One online payment per order**, covering every part paid online, one way for all of it: Mobile Money
    through MarzPay or OlyCash (the buyer picks, D15) or card through MarzPay when the Admin has card on. Parts
    paid online wait as **Awaiting payment**: their stock is held but the shop is not told. Paid, they become
    Placed and the shop hears as for any order. Unpaid an hour after the order, they are cancelled and their
    stock released; the buyer can pay again until then.
  - Each shop switches on **Mobile Money** (on by default) and **card** (off); pay on delivery stays set per
    delivery area (D40).
  - **The shop ledger is one signed sum per shop**: above zero Kheengz holds the shop's money, below zero the
    shop owes. What a shop owes therefore comes out of its next online sale by itself (D14's proposal).
  - **A part paid online** posts: the sale (+ its total), its share of the gateway fee, the commission (rate x
    items + the fixed fee) and the service fee. Then the shop's whole balance is **paid out at once** (D22) if it
    reaches the minimum (UGX 500 to Mobile Money, 2,500 to a bank) and the shop has a Verified destination: the
    payout fee and the payout are posted as it is queued. A payout that still fails after three tries is posted
    back (Payout returned), the vendor and the Admin are told, and it goes out with the next sale or when the
    Admin retries it.
  - **A part paid on delivery** posts the commission and service fee as owed when it is delivered or collected.
  - **A paid part cancelled or returned**: the buyer cannot cancel a paid part on the site (they call the shop);
    when the shop or Kheengz cancels it, the buyer is owed the full part back, refunded by the Admin from the
    wallet and recorded (as GiftNest records refunds). The ledger posts the refund against the shop and returns
    the commission and service fee; the gateway and payout fees stay with the shop.
  - **Paying what is owed**: a Mobile Money prompt from the shop's Money page for exactly what it owes. Kheengz
    carries the gateway fee on these.
  - **Hiding (D28)** is checked after every ledger change and daily; the shop is warned by SMS and in the bell
    three days before the day limit, or past 80% of the amount limit.
  - **Fees**: the gateway's own figure when its answer carries one (MarzPay's `charge`), else the published rate
    (MarzPay Mobile Money 3%, card 5%; OlyCash 3% until OlyCash confirms). Payout fees follow MarzPay's published
    bands for both wallets until OlyCash gives its own.
  - **Locally nothing moves money**: `PAYMENT_DRIVER=sandbox` puts Approve and Decline on the buyer's waiting
    screen (approved by itself after 25 seconds) and marks payouts paid at once.
- **Why:** bloodykheeng asked for step 6 to be built in full and tested; these are the choices that keep D12, D14,
  D22, D23, D28 and D34 true together. One payment per order is D34's "one Mobile Money prompt for its total". A
  signed ledger makes "what is owed comes from the next payout" arithmetic rather than a rule to remember. Shops
  carry the fees of a sale they cancel because the gateway and the payout were really spent; the commission was
  not earned, so it goes back. **To review with bloodykheeng.**

### D42. Places as a tree, lists that scale, map pins, "in business since" (10 Dec 2026)
- **Decision:**
  - **Delivery areas become a tree of places, as deep as each country needs** (reopens D40's region › area). The
    Admin's one list stays (D40), but any place may hold others: Uganda › Central › Kampala › ... › village, Kenya ›
    Nairobi › Westlands. Each place carries its level's name ("District", "Parish"), free per country.
  - **Uganda is seeded from the official register SDS and NICE use**: region › district › county › sub-county ›
    parish › village (71,217 villages, `sub_locations.xlsx` in SDS), copied once into the API as data.
  - **A shop's terms (fee, usual time, pay on delivery) are set on any place and cover everything under it**; the
    nearest place with terms wins, so "all of Kampala at 5,000, Nakawa at 7,000" is two rows, and a place inside a
    covered one can be marked not delivered to.
  - **Buyers find their place by search** ("Ntinda" shows "Ntinda, Nakawa, Kampala"), never a list of thousands.
  - **A shop asks for a missing place; the Admin adds it** (as category requests), so names stay one list.
  - **No list or tree is sent whole once it can grow**: categories, places and a shop's terms are paged, searched
    and opened level by level; what belongs to one shop or vendor has a hard cap.
  - **Map pins** (latitude, longitude) on shop locations and on the buyer's address at checkout (optional), with
    "Open in Google Maps" and "Directions"; a place may carry one too, optional. Built after the dashboard.
  - **A shop records "in business since"**, the moment its business began (not when it joined Kheengz), stored as a
    `dateTime` in UTC, the first moment of that business day, through the `Moment` cast (coding-notes
    `dates-and-timezones-with-an-ai-agent.md`, rule 7). Any other date a record needs follows the same rule.
  - Order of work: the scale fixes, then step 7, then the dashboard (period, filters, figures and charts as in
    Letshego and NICE), then the maps.
  - **As built:** places sort by name (no Up and Down: nobody orders 84,000 places by hand); a search ranks the
    name itself first, then names starting with it, then the rest, so "Kampala" the district comes before the 35
    villages named after it. A place never moves to another parent (its shops' terms and buyers' addresses mean
    that place). At most 8 levels; at most 300 terms per shop (set them on a bigger place instead).
    The storefront no longer lists a shop's places before the cart: the buyer sees the fee for their place at
    checkout.
- **Why:** bloodykheeng, 10 Dec 2026: the system will be used by many people and in other countries, so pages
  that load everything do not last; Uganda's boundaries from village up are already known and used in SDS and
  NICE; shops in Kenya and elsewhere need their own levels. Asking rather than adding keeps D40's reason (one name
  per place, so every shop in a cart prices the same place).

### D43. Buyers stay in a shop; light and dark on the storefront too (14 Dec 2026)
- **Decision:**
  - **A buyer in a shop stays in it** until they choose to leave: cart, checkout, My orders, an order and Track
    open in the shop's frame (`/shop/<shop>/...`, `<shop>.kheengz.com/cart`), "Start shopping" goes back to the shop,
    and the one way out is a labelled "Visit every shop on Kheengz". The shop's cart is its own lines; lines from
    other shops wait in the whole Kheengz cart (D33 unchanged: one cart in the browser), and the shop's cart says
    so. Checkout in a shop takes only its lines.
  - **Light and dark is one choice for the whole site**, storefront included (it was dashboards only, the
    storefront keeping the shop's look, D19). In dark mode a shop keeps its identity: its colour is lifted until
    it reads on the dark page; bands and photos keep their own colours.
- **Why:** bloodykheeng, 14 Dec 2026: "when I am in a shop I can easily leak back to the main site when it is not
  yet my intention", "Start shopping does not mind the shop I'm on", "I'm not seeing theming dark or light mode".
  Shops sell under their own name and address (D19, D26); a buyer sent to the marketplace mid-purchase is a sale the
  shop may lose.

### D44. The dashboard's home: figures for a period and a shop, each opening its rows (14 Dec 2026; delegated)
- **Decision:** the home page carries, for Kheengz (every shop) and a vendor's people (their shops) alike:
  - one period bar (Today / Week / Month / Quarter / Year so far, Pick days) and one Filters dialog (which shop), all
    in the address; one sentence saying what is shown;
  - **Needs you now**: what to act on today (orders waiting, refunds to send, failed payouts, reviews, requests), each
    a link to its list;
  - figure cards: orders placed, value ordered, average order, handed over, cancelled or returned, commission, each
    against the same number of days just before, with a hover card that gives both figures in full;
  - charts: orders and value by day, week or month; where the orders went; how they were paid; top shops and
    products;
  - **every figure opens exactly the rows it counted** (the orders list's `moved` window, one definition shared with
    the figures), and the shortcuts below.
  Orders count when the shop was told (`placed_at`); handed over and stopped by the step's own time.
- **Why:** bloodykheeng, 10 Dec 2026: "a better dashboard with filters and charts and card numbers and also global
  filters then shortcuts; get ideas from the MRDRS dashboard or Elevate Pesa or NICE or Letshego", and 14 Dec 2026:
  "work on all of these". Built from Letshego's (the newest foundation) and the coding notes' dashboard rules: one
  period bar, figures against the days before, an arrow to the rows behind each figure, never a figure the system
  does not compute.

### D45. The phone app runs a whole business without the web, offline first (14 Dec 2026)
- **Decision (settled):**
  - **Everything a vendor and their staff do on the web, they can do in the app**: Sell on Kheengz (apply, confirm
    the email), sign in, forgot password, the home figures, orders, products with photos from the camera, stock,
    money and payouts, riders, the business (papers, team, payout numbers), each shop (look, delivery, sections),
    notifications and profile. Kheengz's own back office (reviews, settings) stays on the web for now.
  - **Offline first**: the app keeps the shop's own data on the phone and works without a network; what was done
    offline is sent by itself when the network returns. How that shows changed on 15 Dec 2026: quietly, as in
    WhatsApp (D50), not a sync line on every screen.
- **Which work is offline (agreed 14 Dec 2026)**, feature by feature ([plan-mobile-app.md](plan-mobile-app.md) §2):
  reading everything, editing products and riders, and the places the shop uses (its delivery areas, the places above
  them and those used recently) **offline**; moving an order, stock changes, and **recording a sale or an order the
  shop took itself** (walk-in, phone call, WhatsApp; cash now, cash on delivery or Mobile Money paid straight to the
  shop) **offline, confirmed by Kheengz** (saved as Waiting, then accepted or refused with the reason); online
  payments, payouts, payout numbers, sign-up, password resets and searching every place **online only**, saying so
  plainly. bloodykheeng: "pay on delivery doesn't need [the network], also orders made off the app, someone can
  record them too", and frequently used places kept on the phone.
- **Commission on orders a shop takes itself (settled 14 Dec 2026):** an order by phone call or WhatsApp, recorded in
  the app, pays the commission like any order (D4); paid in cash or to the shop's own Mobile Money, it is owed as on
  pay on delivery (D14) and comes off the next payout or is paid by a prompt. bloodykheeng: "I think we should
  commission them too". Walk-in counter sales keep D27: no commission (confirmed the same day: "no, they shouldn't").
- **Why:** bloodykheeng, 14 Dec 2026: "that app should be professional that someone can use it fully even without
  needing the web, cos in Uganda many people have no laptops", and "the app should be offline first, that's a big
  selling point". The rules come from the coding notes (`architecture/offline-first-sync-at-scale.md`,
  `ai-agents/offline-and-online-explaining-to-clients.md`) and Letshego's and MRDRS's field apps.
### D46. The whole marketplace in the phone app too, buyers included (14 Dec 2026)
- **Decision:** the app is the marketplace as the website has it, for buyers as well as shops (it replaces D9's "buyers
  keep the website" for the app; the website stays). **One app**: it opens on the marketplace (shops, categories,
  search, a shop in its own look, products, cart, Buy now, checkout with the phone code and no account, My orders,
  Track); **Sell on Kheengz** and **My shop** switch to the shop side (D45) once signed in. Links from WhatsApp and
  TikTok still open the website, and open the app where it is installed (app links, later).
- **Offline for buyers:** browsing what was seen keeps working; placing an order and paying need the network (D45's
  online only), said plainly.
- **Built (15 Dec 2026, first version):** the app opens on the marketplace (tabs Home, Categories, Cart, Orders,
  Account), or on the shop side when its signed-in person was last there; My shop and Shop on Kheengz switch sides. The
  buyer's cart, orders and details are kept in their own file on the phone, apart from the shop's data.
- **Why:** bloodykheeng, 14 Dec 2026: "the buyers now, where do they log in in the app to place orders? ... the whole
  marketplace as it is in web needs to be there on phone too". One app because people find and install one, a shop
  owner also buys, and the account and phone code are shared; Jumia-style separate seller apps split the audience.
### D47. Buying needs no account and no code; an account later gathers every order (14 Dec 2026)
- **Decision (bloodykheeng):** a buyer orders with a name and a phone (email optional), with no account and **no
  code at checkout**, on the app and the website. This replaces D40's phone code before ordering. If they create an
  account later, with that phone or email (confirmed once by a code), **every order made with it appears under the
  account**.
- **How (agreed 14 Dec 2026: "a code always is so expensive"; to build with the buyer side, D46):** the phone stays required (the rider calls; SMS says what
  happens); each shop confirms every order within 24 hours anyway and can call before sending, which is the guard
  against made-up orders. A code is asked only to **see past orders on a new phone** ("My orders": someone typing your
  number must not read your orders) and when **creating an account**. Track by phone and order number stays.
- **Why:** bloodykheeng, 14 Dec 2026: "allow one to shop or buy without needing to log in or create an account, as long
  as we can get their phone or email; we need to make people's lives easy and smooth, this is 2026, no need of
  suffering; in future in case they create an account they can still see all their orders under that account".
- **Built (15 Dec 2026), the website and the API, then the app:** checkout asks for the phone in a box (a browser that
  confirmed a phone before keeps using it). The order is placed for that phone; the device keeps the order's key (the
  `checkout_id` it made, never shown anywhere), sends it as `X-Order-Key`, and with it follows, pays and cancels that
  order only. "My orders" lists the orders placed on this phone, and offers the code to see every order of a number.
  An order placed without a code changes nothing a buyer who confirmed that phone saved (name, email, places).

### D48. The brand line: "Shop like a king. Be served like a queen." (14 Dec 2026)
- **Decision (bloodykheeng's choice of the lines proposed):** Kheengz (said like "kings"), in royal green and gold
  (D8), opens with **"Shop like a king."** and **"Be served like a queen."** The app's opening (about 3.5 s, while the
  app starts; bloodykheeng found 1.4 s too fast): the K mark grows in, the gold crown drops onto it, "Kheengz" rises
  with a gold shine, then the two lines arrive **a word at a time**, "king" and "queen" landing in gold under a small
  sparkling crown; it leaves by **lifting away** (rising, growing a little and dissolving onto the app); still, with
  no movement, when the phone asks for reduced motion. Other lines kept for marketing: "Shop like royalty.", "Every
  buyer is royalty here.", "Where every order is served like royalty.", and for sellers "Your shop, your kingdom."
- **Why:** bloodykheeng: "a smooth animation for our splash screen, Kheengz with a nice tagline, i.e. shop with us and
  you'll be served like a prince or princess or land of royalty ... very fantastic taglines".
### D49. Sales a shop records itself: walk-ins, phone calls, WhatsApp (14 Dec 2026; delegated details)
- **Decision:** the app records a sale or an order the shop took itself, offline (D45), as an order like any other,
  so stock, the orders list, the figures and the money stay in one place. Each order says **how it came**
  (`channel`: Marketplace, Walk-in, Phone call, WhatsApp) and, when recorded on a phone, who recorded it, when it
  happened (the phone's time, clamped) and on which device; its id is made on the phone, so a repeat is the same sale.
  - **Walk-in** (counter sale, D17, D27): handed over at once (Collected), the stock sold at once, paid **cash** or by
    **Mobile Money to the shop**; the buyer's name and phone are optional; **no commission and no service fee**.
  - **Phone call / WhatsApp:** to deliver or to collect, starting **Confirmed** (the shop took it), the stock held;
    the buyer's name and phone required (the rider calls); paid on delivery, or already paid to the shop in cash or
    Mobile Money; **commission owed when handed over, like pay on delivery** (D45, bloodykheeng); no service fee
    (Kheengz brought no buyer); the buyer gets the SMS with the order number and the tracking link.
  - **Prices:** each line at the shop's own price for this sale (the listed price by default).
  - **Numbers** stay Kheengz's (`KZ...`, never reused), given when the sale reaches Kheengz; before that the phone
    says "Number when sent".
  - **Stock short when it arrives** (sold online meanwhile): refused with how many Kheengz has, kept on the phone
    with "Send again" after the stock is counted; D37 (never below zero) stands.
- **Why:** bloodykheeng, 14 Dec 2026: "pay on delivery doesn't need the network; orders made off the app, someone can
  record them too", "we should commission them too", walk-ins "no, they shouldn't".

### D50. Sync is quiet, as in WhatsApp (15 Dec 2026)
- **Decision (bloodykheeng):** the phone app sends and receives in the background without saying so. No sync bar, no
  Sync button, no "All sent". Work not yet sent carries a **small clock** on its own item (an order's row, a product's
  row, a photo, a line on the page), muted, never a coloured banner. Only two things earn a line under the bar: **no
  network** ("Waiting for network", grey; the work is kept and sends by itself) and **Kheengz refusing something**
  ("1 change was not accepted · See why", which opens the list of refusals with their reasons: open it, send again, or
  let it go). Pull down on a list or a product to refresh by hand. Work saved while a pass runs gets one more pass at
  once (a photo had waited for the timer). This replaces D45's "the screen always says where things stand".
- **Why:** bloodykheeng, 15 Dec 2026: "every time the sync button is loading, that ugly; the app looks as if it is
  unprofessional; it should be like how you see WhatsApp, it doesn't put sync everywhere, things just happen smoothly
  and everything feels natural".

### D51. Products made and changed on the phone, offline too (15 Dec 2026; delegated details)
- **Decision:** the app adds and edits a whole product as the website does (plan-mobile-app.md step 3), in three steps
  the person moves between freely: **Basics** (shop, name, category searched by its path, description, sections, collect
  only), **Details** (what the category and its parents ask, required ones marked) and **Prices** (up to 3 options like
  Size or Colour, each combination with its price, was-price, unit, stock tracked or not, reorder level, bulk prices,
  SKU, barcode, offered or not). Leaving with changes not saved asks first.
  - **Offline:** a new product gets its id on the phone and is saved once however often it is sent (a repeat answers
    "Already saved."); changes are sent whole; kinds made on the phone are matched by their option values. Put on
    sale, hide, delete a draft, remove a photo and make a photo the cover wait in order behind it. The form's lists
    (categories with their details, units, the shops' sections and places) are kept on the phone
    (GET app/catalogue), refreshed every 6 hours and when the form opens online.
  - **Refused:** a refused save keeps the phone's copy with "Fix it"; a refused action (the last photo of a product on
    sale removed) puts the product back as Kheengz has it, with the reason.
  - **Words (bloodykheeng: "24 free sounds unprofessional", "none free, what's that"):** Available, On hand, Reserved;
    In stock, Low stock (at or below the reorder level), Out of stock; Draft, On sale, Hidden.
  - **Photos:** full screen on a tap (swipe between them, pinch or double-tap to zoom, drag when zoomed), made the cover
    or removed there; while one uploads it shows how far it has got.
  - **The Products tab** filters by status, category, section and shop, shown as chips to remove, beside the stock tabs.
- **Why:** bloodykheeng, 15 Dec 2026: "continue with phase 3 and finish it fully and test", "I see no filters, i.e.
  categories", "images lack maximisable or minimisable", "it's better you show the progress".

### D52. Choosing a category one level at a time, the shop's own trades first; boxes say what to type (15 Dec 2026)
- **Decision:**
  - **The category is chosen one level at a time** (as Shopify's picker does), with search across every category:
    at the top, "For your shop" lists the top categories of the shop's type (`ShopType::categoryRoots`: a grocery shop
    sees Groceries and Household first), then "Other categories"; a category with more inside opens, one with nothing
    inside is chosen. A missing one is asked for from the picker ("Not here? Ask Kheengz to add it", online).
  - **Category and sections are told apart on the form:** Category, "Where buyers find it on Kheengz"; Sections in your
    shop, "Your own groups, shown as the menu of your shop's page". A new section can be made from the product form
    (online).
  - **Groceries gained what a supermarket sells:** Dairy & eggs, Meat & fish, Bread & bakery, Sugar, tea & coffee,
    Spices & sauces, Baby food, Soap & detergents, Toiletries.
  - **A box's placeholder says what to type** ("Enter the product name"), never a sample name, place or number, on the
    website and the app; rules go in the hint, and errors state the rule ("10 digits starting with 07").
- **Why:** bloodykheeng, 15 Dec 2026, as a supermarket owner adding products: "the categories list shows toys, baby
  toys, what do you mean by this", and "placeholders in forms don't use names of product or people ... put words like
  enter item name".

### D53. Sections inside sections, and no depth fixed in code (15 Dec 2026)
- **Decision:**
  - **A shop's sections sit inside each other** (Audio › Earphones › Wireless, as Oraimo and Jumia arrange theirs): a
    name once among the sections beside it ("Clothing" under Women and under Men), Up and Down among those, a section
    moved elsewhere with its own sections, one with sections inside removed only once they are moved out.
  - **A section's page, filter, homepage row and menu count hold what is in the sections inside it.** The shop's menu
    shows the top sections; a section's page shows the way back up and its own sections as chips ("All · Wireless
    speaker · Earbuds"). A section turned off hides the sections inside it.
  - **How deep and how many live in `config/catalogue.php`** (categories 10 deep, sections 5 deep, 300 sections a shop
    by default), raised there or in the server's environment; screens ask the API (`can_hold_more`), never a number of
    their own. Text columns take the default length (255); limits are validation rules.
- **Why:** bloodykheeng, 15 Dec 2026, with Oraimo's and Jumia's pages: "what happens if someone wants to nest his
  things, like 3 levels ... some can even go up to 4", "let us be free to raise to any we want, not hardcoding 4",
  "same to sections, be serious, it's shops that use this system most, they need to arrange their items well", and
  on `string('slug', 80)`: "most of these strings you don't need to limit".

### D54. Restaurants and food places, with add-ons (15 Dec 2026; to be designed)
- **Decision:** Kheengz will serve restaurants: a Restaurant shop type, a menu of dishes, add-ons with their own
  prices ("extra cheese", "a soda with it"), opening hours and preparation time. Planned in Phase 2 (WORK-PLAN.md); the
  details (required or optional add-ons, how many a buyer picks) are settled when it is designed.
- **Why:** bloodykheeng, 15 Dec 2026, asked how a restaurant would add its products: "yah we can add them, the add-ons".
- **Words kept:** On hand, Reserved, Available stay (bloodykheeng: "let's stay with On hand / Reserved / Available, but
  the help overlays or tooltips should explain better"): each opens what it means, with the product's own numbers
  ("24 on hand − 4 reserved = 20 available"), on the phone and the website, and the website uses the same words.

### D55. The business's zone comes from the server; the apps write none (17 Dec 2026; from MRDRS's note)
- **Decision:**
  - **One zone for now, the server's setting** (`BUSINESS_TIMEZONE`, Kampala), sent as `business_timezone` in the
    sign-in, confirmed-email, profile and app-status answers. The website and the phone app work out "today", the
    week, the month and the year on it; the phone keeps it for offline starts. No zone or offset is written in either
    app; a missing or unknown zone falls back to the device's own clock (never a fixed `+3`).
  - **When a shop opens on another clock** (Kigali is UTC+2; Nairobi and Dar es Salaam share Kampala's), the zone
    moves onto the vendor (or shop) and those answers send that one, with `ReportScope` reading the vendor's days.
    Server-only: the apps already take whatever zone they are sent. Not built before such a vendor exists.
  - **Day ends stay inclusive** (`23:59:59`), held by a test: no column keeps fractions of a second, so it equals
    half-open today; half-open the day one does (kheengz-laravel `docs/timezone-handling.md` "Day bounds").
- **Why:** MRDRS's note of 16 Dec 2026 (coding-notes `project-inbox/kheengz/done/`), checked against this code: the
  phone and the website each had `"Africa/Kampala"` written in, the phone a fixed UTC+3 fallback, and D40's places
  already plan for shops in Kenya and beyond. The owner's rule (coding-notes `dates-and-timezones-with-an-ai-agent.md`
  §1): the business's zone for what it counts, from the server, never a fixed offset in code.