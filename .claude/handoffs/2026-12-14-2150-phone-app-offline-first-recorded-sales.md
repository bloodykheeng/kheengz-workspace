# Handoff — the phone app: offline first, recorded sales, forms in steps
_Date: 2026-12-14 21:50 · Author: Claude_

## Goal
Make `kheengz-mobile` (React Native, Expo SDK 58) a professional app a vendor can run the whole business from without
the web, **offline first**: sign-in screens done properly, orders read and moved offline, sales the shop records
itself (walk-ins, phone calls, WhatsApp), and test everything on bloodykheeng's own phone.

## Status
Done and pushed (all four repos on `farouk`, coding notes on `main`). Next: **Add stock in the app**, then the buyer
marketplace (D46).

## What changed
### kheengz-mobile (public repo; ~13 commits today)
- **Sign-in screens** ([src/app/(auth)/](../../kheengz-mobile/src/app/(auth)/)): sign in (Show / Hide password,
  `app: "shops"`), **Sell on Kheengz in 3 steps** (You / Your business / Agree and send), confirm the email by code,
  forgot password (3 steps). zod + react-hook-form, errors under each box with red borders.
- **The session survives offline** ([src/ctx.tsx](../../kheengz-mobile/src/ctx.tsx)): token + person in SecureStore; only a
  401 signs out. Bug found on the phone and fixed: `GET auth/profile` answers `{ message, user, permissions }`.
- **Structure**: `src/app/(app)/_layout.tsx` is a Stack with SyncGate; tabs in `src/app/(app)/(tabs)/` (Home, Orders,
  More); inner pages over the tabs, full screen, without the tab bar: `orders/[id]`, `notifications`, `record`.
  Top bars never repeat the tab name ([HeaderTitles.tsx](../../kheengz-mobile/src/components/HeaderTitles.tsx): Home =
  crown + Kheengz + bell; Orders = the shop's name + "+ Record"; More has no bar).
- **Offline engine** ([src/sync/engine.ts](../../kheengz-mobile/src/sync/engine.ts), [src/db/local.ts](../../kheengz-mobile/src/db/local.ts)):
  expo-sqlite tables `shop_orders`, `products`, `outbox`, `sync_state`, `meta` (schema v2); first download before the
  app opens ([SyncGate.tsx](../../kheengz-mobile/src/sync/SyncGate.tsx), "Getting your shop ready", N of M records);
  sync on network return (NetInfo callback), app to front, every 60 s, pull to refresh; one pass at a time; outbox first
  (steps with phone-made ULIDs + `moved_at`), then probe + pages + ids; a refusal kept with Kheengz's reason; the
  sync line ([SyncLine.tsx](../../kheengz-mobile/src/sync/SyncLine.tsx)); `useLocalRead` (a store subscription keyed
  by the read and its inputs) instead of fake effect deps.
- **Orders**: list from the phone (tabs per step with counts and a sentence, search, 20 at a time, "Showing X of Y");
  an order screen with moves saved offline and chained (`nextSteps` mirrors `ShopOrderStatus::next`).
- **Record a sale** ([src/app/(app)/record.tsx](../../kheengz-mobile/src/app/(app)/record.tsx)), D49: 3 steps
  (The sale / The buyer / Payment), zod + react-hook-form with `useFieldArray`, product picker from the phone
  (kinds, price, free; none-free greyed), quantity limited to free stock, the listed price with quantity breaks
  (`unitPriceFor`, same rule as the API) or the shop's own; saved as `local-<ulid>` "Number when sent"; when sent the
  outbox remaps steps and `meta sent:<local>` makes an open screen follow to the real order (`currentId`).
- **UI kit** ([src/components/ui/](../../kheengz-mobile/src/components/ui/)): TextField/FormTextField, Button, Notice,
  ChoiceCards/Checkbox, AuthScaffold, Icon (SF/Material: incl. crown, bell), **Dialog** (`useDialog`: header + X,
  themed; never `Alert.alert`), **Skeleton**s, **Steps** (StepBar + StepFooter).
- **More**: Notifications (bell with unread count; tap opens the notice to read, "Open the order" inside), Looks (as
  the phone / light / dark via `Appearance.setColorScheme`), Sign out (warns about unsent steps, wipes the copy).
- **The opening** ([src/components/Intro.tsx](../../kheengz-mobile/src/components/Intro.tsx),
  [IntroWords.tsx](../../kheengz-mobile/src/components/IntroWords.tsx)): crown drops onto the K, "Kheengz" with a
  shine, "Shop like a king. / Be served like a queen." word by word (king/queen gold under a sparkling crown), lifts
  away (~3.5 s, while the app starts; still with reduce motion).
- README and CLAUDE.md carry the rules (forms, steps, dialogs, skeletons, top bars, inner pages, test on the phone).

### kheengz-laravel (~11 commits)
- `POST auth/login` takes `app: "shops"`: an account with no vendor gets 403 `role_not_on_app` **before a token**.
- Shop orders list returns `statuses` (count per status).
- **Sync** (copied from Letshego): [app/Support/SyncKinds.php](../../kheengz-laravel/app/Support/SyncKinds.php),
  [SyncController.php](../../kheengz-laravel/app/Http/Controllers/Api/V1/SyncController.php): `GET sync/changes`,
  `sync/{kind}`, `sync/{kind}/ids`; kinds `shop_orders` (open + last 90 days, `KEEP_DAYS`) and `products`
  ([SaleProductResource](../../kheengz-laravel/app/Http/Resources/SaleProductResource.php), with option values loaded
  and the shop's name).
- Moves from the phone: optional `id` (repeat = "Already saved", another order's id = 409) and `moved_at` (clamped to
  now and not before the last step); steps keep `moved_at`, `device`; figures/tracking read `moved_at`; a refusal
  says who stopped the order and why (`OrderFulfilment::whyNot`).
- **Recorded sales** (D49): [RecordedOrders](../../kheengz-laravel/app/Services/RecordedOrders.php),
  `POST shops/{shop}/recorded-orders` (`can:fulfil,shop`); `OrderChannel` enum; `PaymentMethod` gains `Cash`,
  `Mobile Money to the shop` (`isOnline` = Mobile Money/Card only; checkout limited to `marketplace()`); orders get
  `channel`, `recorded_by/at/device`, nullable buyer phone/id; commission owed when handed over for Phone/WhatsApp,
  none for walk-ins, no service fee for recorded sales; buyer SMS `OrderNotices::recorded`.
- `StockLedger::apply` touches the product so the phone's products resync with true free stock.
- Create migrations edited in place (dev rule) and the dev MySQL altered by hand to match (no data lost).
- Docs: [docs/phone-app.md](../../kheengz-laravel/docs/phone-app.md) (everything above), orders.md (`statuses`),
  docs/README index (dashboard.md, phone-app.md).

### kheengz-nextjs (1 commit)
- Types mirror D49 (`PaymentMethod` + `OrderChannel`, `MarketplacePaymentMethod` for checkout, buyer phone nullable);
  order detail handles no phone and shows "Recorded by the shop: <channel>".

### Workspace docs
- [docs/decisions.md](../../docs/decisions.md) **D45–D49**; [docs/plan-mobile-app.md](../../docs/plan-mobile-app.md)
  (parity table, offline table agreed, sync design, four times, who may sign in, Google sign-in, Expo SDK 59, 90-day
  window, step order); [docs/lessons.md](../../docs/lessons.md) (one app's servers at a time; read response shapes; walk
  phone screens on the phone); README "Running" table; CLAUDE.md "Servers on this PC".
- Tracker `fahim/changes/2026-12-10 bloodykheeng changes/issues.md` rows 53–65 (not a repo).

### coding-notes (main, pushed)
- `ai-agents/my-profile-and-introductions.md` (bloodykheeng's profile; Kheengz is personal, never in work intros;
  PPDA CMS = Contract Monitoring System).
- `ai-agents/dev-pc-memory-and-servers.md` (16 GB, one app's servers at a time).
- `reactnative-expo/test-on-a-usb-phone-with-adb.md` (testing on the USB phone).
- `architecture/offline-first-sync-at-scale.md`: check the role before downloading; never a dead-end refusal.
- `project-inbox/letshego|mrdrs/2026-12-14-from-kheengz-wrong-role-dead-end-after-download.md` (+ README rows).

## Uncommitted / in-flight
None: all committed and pushed (workspace, laravel, nextjs, mobile on `farouk`; coding-notes on `main`). Only the
mobile app's local `.env` (git-ignored) points at `http://192.168.1.3:8000/api`.

## Next steps
1. **Add stock in the app** (plan step 3): a Stock screen (kinds with on hand / free, running low, none free), "Add
   stock" (new delivery, returned), count, damaged, moved, offline, confirmed by Kheengz. API: idempotent stock
   movements with a phone-made `id` and `recorded_at` (like moves), product resync already in place. Rename the web
   stock page's "Received" to **"Add stock"** to match (bloodykheeng chose the wording).
2. Products editing in the app (details, kinds, prices, photos from the camera, queued uploads).
3. The buyer marketplace in the app (D46) with **no-code checkout** (D47) on app and web: name + phone, code only for
   past orders on a new phone and for an account; account later gathers orders by phone/email.
4. Money, riders, the business and shops in the app; Google sign-in (plan §4b, development build).
5. Upgrade to Expo SDK 59 when it is `latest` (it was `next` 59.0.1); until then Expo Go's auto-update off on test phones.

## Decisions settled this session
- **D45** the app runs the whole business without the web, offline first; offline table agreed (reading, products,
  riders, places on the phone offline; moves, stock, recorded sales offline + confirmed; payments/payouts/sign-up/
  resets online). bloodykheeng: "many people in Uganda have no laptops", "offline first is a big selling point".
- **D46** one app, opening on the marketplace; Sell on Kheengz / My shop switch to the shop side. Rejected: a separate
  seller app (splits the audience).
- **D47** buying needs no account and **no code at checkout** ("a code is so expensive"); phone required (rider, SMS);
  code only for past orders on a new phone and creating an account; an account later gathers all orders.
- **D48** "Shop like a king. Be served like a queen." (bloodykheeng's choice; "Shop like royalty." kept for marketing).
- **D49** recorded sales: walk-ins (cash/Mobile Money to shop, no commission), phone/WhatsApp (commission owed when
  handed over: "we should commission them too"; walk-ins "no, they shouldn't"); stock short refused, never below zero.
- Wording "Add stock" over "receive". Inner pages without tabs. More resets to its menu. Notifications open to read
  (no forced navigation). Top bars never repeat the tab name. Every form zod + RHF with errors under boxes; long forms
  in tappable steps. Light/dark choice in More.

## Still open
| Question | Blocks | Recommendation |
| --- | --- | --- |
| Expo SDK 59 timing | nothing now (Expo Go update would) | upgrade once `expo@latest` is 59 |
| Phone's IP keeps changing (DHCP) | testing on the phone over Wi-Fi | reserve 192.168.1.3 for this PC in the router, or `adb reverse` |
| Products editing / photos offline | step 3 | queue photo uploads; edit offline, newest edit wins |

## Gotchas & context
- **16 GB PC**: run only the phone app's servers (API `--host=0.0.0.0`, queue, Expo); website `next dev` and Reverb off.
  VS Code froze twice today with everything running. One heavy check at a time. [[dev-migrations-and-coding-notes]]
- **Testing on the phone**: adb at `C:\scrcpy-win64-v3.3.1\adb.exe` (Galaxy S10, `SM_G973F`); screenshot helper in the
  session scratchpad (`shot.ps1`, gone after reboot: rebuild from the coding note). Open the app with
  `adb shell am start -a android.intent.action.VIEW -d "exp://192.168.1.3:8081" host.exp.exponent`. Wi-Fi off/on with
  `svc wifi disable|enable`. Never send Escape (keyevent 111): it closes modals.
- Expo restarts are needed after adding a package or changing `.env`; typed routes regenerate only while Expo runs.
- The phone's DB schema is v2; a v1 phone re-runs the first download for products (brief).
- `firstDownloadDone` needs every known kind done: adding a kind makes phones download it before opening.
- Dev data now has test orders KZ122026011–016 (011 Packed, 012 Cancelled, 013/014 Placed, 015 walk-in Collected,
  016 phone order Packed) and buyer `256700000097`; SMS driver `log`.
- Internet dropped several times this session: pushes retried; check `git status -sb` for `[ahead N]`.
- Next.js: `AGENTS.md` in kheengz-nextjs is regenerated by `next dev`.

## Where the record lives
- Docs: workspace `docs/decisions.md` (D45–D49), `docs/plan-mobile-app.md`, `docs/lessons.md`;
  `kheengz-laravel/docs/phone-app.md`; `kheengz-mobile/README.md`, `kheengz-mobile/CLAUDE.md`; coding notes above.
- Session transcript: `C:\Users\bk\.claude\projects\d--coding-bloodykheeng-projects-fahim\3f7322d1-badf-482e-8ace-5a2455ee623f.jsonl`
  (~140 MB). **Grep it, never read it whole.**

## How to verify
- BE: `cd kheengz-laravel && vendor/bin/pint --dirty --format agent && vendor/bin/phpstan analyse && php artisan test --compact`
  (215 tests) and `composer test:mysql`.
- App: `cd kheengz-mobile && npx tsc --noEmit && npx eslint src`.
- Web: `cd kheengz-nextjs && npx tsc --noEmit -p tsconfig.json`.
- On the phone: API `php artisan serve --host=0.0.0.0 --port=8000` + `php artisan queue:work`, `npx expo start`
  in kheengz-mobile, open `exp://<PC address>:8081`; sign in as `demo-vendor@kheengz.com` (password in
  `database/seeders/DemoShopSeeder.php`); record a walk-in, then a phone order with Wi-Fi off; check with tinker.
