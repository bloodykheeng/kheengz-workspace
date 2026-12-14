# Lessons learnt on Kheengz

What went wrong while building Kheengz, how it was found, and the rule now. Read it before a step starts; add to
it the day a lesson is learnt. Rules that hold for every project also go into coding-notes.

## Tests on SQLite, production on MySQL

The API's tests run on SQLite in memory: fast, nothing to set up. Production runs MySQL 8. Twice the suite was
green while the app was broken on MySQL.

| Date | What happened | How it was found | Why SQLite passed |
| --- | --- | --- | --- |
| 5 Dec 2026 | Moving a homepage block failed: `Unknown column 'name'`. `HasSortOrder` broke ties by `name`, and `shop_home_sections` has none. | The vendor journey in the browser (Playwright on the dev API, which is MySQL) | SQLite reads a double-quoted unknown column as a string, so `order by "name"` sorted by a constant |
| 7 Dec 2026 | The stock movements list came back oldest first inside a newest-first list; seven paged lists had no tie-break, so a row could also show on two pages while another never showed. | The first full run of the suite on MySQL | SQLite happened to return rows written in the same second in the order they were written |

Also on 5 Dec 2026: SQLite's `LIKE` ignores a backslash escape unless the query says `ESCAPE`, so a search for
`50%` matched everything. `App\Support\Like` writes the escape character out for both databases.

**The rules now:**

1. **Run the suite on MySQL before a step is committed:** `composer test:mysql` (setup in
   `kheengz-laravel/docs/environment-setup.md`). SQLite stays for the quick loop while working.
2. **A rule that lives only in prose drifts; make it a test.** The tie-break rule was already in
   `kheengz-laravel/docs/list-sorting-3-state.md` (copied from SDS) but its test was not copied, and seven lists
   missed it. `tests/Feature/Api/ListSortStabilityTest.php` now checks every list; `SortOrderTest` checks every
   ordered table has the column its ties are broken by.
3. **When copying a pattern from another project, copy its guard test with it,** not only its code and doc.
4. **Every list ends on its key, descending** (`->orderBy('id', 'desc')` after `defaultSort`), and every
   storefront order ends on `products.id`. A ULID is a millisecond copy of the timestamp that tied, so it also
   keeps the true order inside one second.

## Smaller ones

| Lesson | Rule now |
| --- | --- |
| The e2e cleanup failed on a `restrict` foreign key after homepage blocks were added | A new table under a shop is added to `CleanupE2eAccounts` in the same change |
| A Playwright label matched two fields ("Question 1" and "Remove question 1") | `getByLabel(..., { exact: true })` when labels share words |
| Next's `PageError` was used for an empty result | Error components are for error boundaries; an empty result is an `EmptyState` |
| MaxMind's free database turned out to be for internal use only | Read a service's licence page before calling it free |
| Work started on `main` | Every repo works on `farouk`; `main` keeps only the first commits |
| A production build run on a machine refused every photo (`400`: "url" parameter is not allowed) and could not sign in | Next's image optimizer refuses private addresses in any build, so `next.config.ts` serves photos as they are when the API is on one; `.env.production` is empty on a machine, so a local production run loads `.env.development` first (`docs/e2e-testing.md`) |
| `next dev` streams every page, so a missing shop's real 404 and the cache refreshes only show in a production build | Before a step is committed, the e2e suite also runs against `next build && next start` with `E2E_PRODUCTION=1` |
| Every grey status (Draft, Inactive, Closed, Hidden, Cancelled) showed in brand green for weeks: the Lara theme has no `secondary` or `contrast` tag, so PrimeReact fell back to the primary colour (10 Dec 2026, a cancelled order in the browser test) | A severity used in `StatusTag` must have a rule in the theme; the missing ones are in `kheengz-nextjs/app/primereact-theme.css`. Look at a new status in the browser, not only in the code |
| The order SMS and labels read right in tests and wrong on screen ("It usually arrives in Same day.", a cancelled order "To collect", Kheengz's cancel blamed on the shop) | Each step's buyer message and labels are read in the browser test of the step, every status, not only the happy path |
| The shop Money page's "Pay out now" sat on the left on a phone (10 Dec 2026), though the right-hand rule was already in coding-notes: `PageHeader` stacked its actions on the left below `sm`, and four pages wrapped their buttons in a `div` of their own | `PageHeader` lays out every page's actions (right on a laptop, full width two to a row on a phone); pages pass the buttons in a fragment. Rule in `kheengz-nextjs/docs/dashboard-patterns.md` §23 |
| The sidebar grew one flat row per page as each step added its own (16 for the Admin by step 6, 10 Dec 2026), though coding-notes already had the grouping rules from NICE (`nextjs/dashboard-sidebar-groups.md`) | Read that note before adding a sidebar entry: a new page joins a group or folder; the folded menu must fit a laptop screen (`e2e/admin/sidebar.spec.ts` checks it). `kheengz-nextjs/docs/dashboard-patterns.md` §24 |
| A radio drawn from the server's answer (the checkout's "Pay now") sprang back for as long as the new quote took; the dev server's slowness hid it, the production build showed it (10 Dec 2026) | A choice the buyer taps shows at once from local state while the server re-quotes; the server's answer then has the last word |
| Orders, Refunds, the Money overview and Notifications opened on a filter (Waiting, To send, Owing, Unread) while the address said nothing; All was the one view with a `?view=` (bloodykheeng, 10 Dec 2026: "very wrong CRUD"), though coding-notes `build-laravel-nextjs-app-with-an-ai-agent.md` already said "No hidden default filters" | A bare list address shows everything; a filter is one the reader picked and it is in the address; what needs attention is a link carrying its filter (`?view=waiting`). `kheengz-nextjs/docs/dashboard-patterns.md` §26 |
| Categories and delivery areas were read whole ("a few hundred rows"), and a shop's delivery was saved whole: fine for the seed, not for 84,000 Ugandan places or a marketplace's growing tree (10 Dec 2026) | Anything that grows is paged and searched on the server, a tree opened a level at a time, a picker searched as you type (D42). Only lists with a hard cap are read whole |
| The categories picker became a server search (pushed 10 Dec 2026) after only the admin e2e ran; the seller's journey, which picks a category, still drove the old dropdown and failed on the next full run (11 Dec 2026) | A change to a shared component runs the **whole** e2e suite on a production build before it is pushed, not the specs of the page it was made for. `grep -rn` the e2e folder for the component's text first |
| `migrate:fresh` in dev stopped the queue worker and Reverb (both read the cache table it drops), and the next checks ran without them (11 Dec 2026) | After a `migrate:fresh`, restart the worker and Reverb before testing anything that queues or broadcasts |
| Every inline `throttle:N,1` (copied from GiftNest) shared one counter per account, or per IP when signed out: a vendor who had browsed was refused the debt prompt (429), and storefront reads used up the IP's sign-ins. Pest never made enough requests to see it; the e2e journey did (11 Dec 2026) | Every inline limit names its counter (`throttle:10,1,debt-prompts`), or uses a named `RateLimiter::for`. A test makes requests elsewhere first, then checks the tight limit still answers (`tests/Feature/RateLimitsTest.php`). Written up in coding-notes `project-inbox/` for GiftNest, Alpha, SDS and MRDRS, which have the same flaw (NICE, Letshego and Elevate Pesa checked, not affected) |
| Inside a shop, the cart button, View cart, Start shopping, a product's category and the footer's Track all linked to the marketplace (`/cart`, `/`, `/c/...`), so a buyer fell out of the shop mid-purchase (bloodykheeng, 14 Dec 2026: "I can easily leak back to the main site"). Every page was built and tested from the marketplace, never walked as a buyer inside a shop | A buying link goes through `useStoreHref` (lib/storefront/scope.tsx), never a fixed path; a shop's page is walked in the browser from the shop's own homepage to the order, and every link on the way is read (`/shop/<shop>/...` or labelled as leaving) |
| A buyer page's failed call (the API still starting) showed the dashboard's PrimeReact toast, "contact the administrator", over My orders (14 Dec 2026): the global error handler took every query, the storefront's too | Buyer pages report their own errors inline, in the shop's style, with Try again; `handleApiError` returns early for a `BuyerApiError` |
| The rate-limit note for GiftNest was written in a `notes-for-giftnest/` folder inside Kheengz (11 Dec 2026), where GiftNest's agent never looks; coding-notes had moved such notes to `project-inbox/` on 18 Nov 2026, but Kheengz's CLAUDE.md still named the old folder (bloodykheeng, 14 Dec 2026: "move them, go learn in coding notes how we work") | A note for another project goes in coding-notes `project-inbox/<project>/` with its header, the README's Open now and Who has done it rows, after checking that project read-only; and every project with the same flaw gets one, not only the one it was copied from. Kheengz's CLAUDE.md now says so |
| The search audit (14 Dec 2026) found three lists with no search (Refunds, a shop's ledger and payouts), two whose box had no label (Queues, the audit trail: a screen reader heard "edit text", and a grep for labels missed them), and four API searches written as raw `like "%{$v}%"` (payments, payouts, orders), where `%` matched every row; `App\Support\Like` existed since 10 Dec but only new code used it. Writing the audit, the agent also overwrote the unused `ListSearch` component it had not read, and had to restore it | A list's search is `ListSearch` with a `label`; an API search is a model `scopeSearch` with `Like`; a new helper is followed by a grep for the old way, not only used in new code. Read a file before writing it, even one that looks unused |
| The backend suite passed for weeks only because a web app was running on :3000: `RefreshStorefront` posted to the developer's STOREFRONT_REVALIDATE_URL from `.env`, which phpunit.xml never blanked. With the web app stopped (14 Dec 2026), 7 tests failed on a connection error | Tests never reach the outside world: `Http::preventStrayRequests()` in `tests/TestCase.php` fails any unfaked call, and phpunit.xml blanks every outward address. Run the suite with the other servers stopped before trusting a green |
| The dev server crashed on every page with Turbopack's 0xc0000142 (a helper process could not start) while the PC had 2 GB free, VS Code 3.8 GB and Chrome 2 GB; a production build ran fine (14 Dec 2026) | Not a code fault: check memory and stop what is not needed; verify with a production build and e2e, which commits need anyway |
