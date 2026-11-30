# Finance Planner – handover notes

These notes are for any developer or AI assistant (Kiro, Gemini, ChatGPT, …) that continues work on this
project. They describe what the app is, how it is built and deployed, why things are the way they are, what
was done step by step, and what is still open. **Read sections 1–3 before changing anything.**

Last updated: 30 Nov 2026 (after commit `84dfcdf`, phone layout).

---

## 1. Quick facts

| | |
|---|---|
| What | Personal finance planner for one person, two currencies (EUR and INR), runs fully in the browser |
| Live site | https://finance-planner-61a1e.web.app (Firebase Hosting, project `finance-planner-61a1e`) |
| Code | GitHub, private repo `datatransferkichu/finance-planner`, branch `main` |
| App file | `public/index.html` – the whole app (HTML + CSS + JavaScript in one file, ~1,860 lines, no build step, no npm) |
| Deploy | Automatic: every push to `main` runs `.github/workflows/deploy.yml` and publishes `public/` to Firebase in about a minute |
| Data | Stays in the user's browser (`localStorage`, key `financePlanner.v2`). Never in the repo, never on a server |
| External calls | Exchange rate (frankfurter.dev, backup open.er-api.com) and the OCR library (tesseract.js 5.1.1 from jsDelivr, with SRI hash). Nothing else |

Repository layout:

```
public/index.html              the app (the only file that is published)
firebase.json                  Firebase Hosting config – publishes ONLY public/
.firebaserc                    Firebase project id
.github/workflows/deploy.yml   GitHub Action: deploy on push to main
.gitignore                     blocks photos, data exports, backups, credentials
HANDOVER.md                    this file (not published – it is outside public/)
```

---

## 2. Rules for whoever works on this next

1. **Get the latest code first** (`git pull`). GitHub `main` is the single source of truth.
2. **A push to `main` goes live immediately.** Test before pushing. Prefer working on a branch and merging when
   it is tested.
3. **Never commit personal data**: no receipt photos, no exported data files (`finance-backup-*.json`), no
   screenshots with real numbers, no tokens or keys. `.gitignore` covers the usual cases – keep it that way.
   Never paste the user's real transactions or receipts into an AI chat; use sample data.
4. **Keep `firebase.json` publishing only `public/`.** Publishing the repo root once exposed `/.git/` on the live
   site for a few minutes (see log, step 22). Do not change `"public": "public"`.
5. **Secrets live only in GitHub** (repository secret `FIREBASE_SERVICE_ACCOUNT`). Never print, log or commit them.
6. **Everything is one file.** Keep the existing style: plain JavaScript, no frameworks, no build tools, no new
   dependencies without a good reason. Escape all user text with `esc()` before putting it into HTML.
7. **Test in a real browser at desktop width and at phone width (390 px)** before pushing – see section 6.
8. **Do not guess dates or money.** The user explicitly wants: receipt date taken from the receipt (never "today"),
   saved amount = exactly what was paid, and a visible warning when something could not be read.

---

## 3. How the app is built

### 3.1 Page structure
`<header>` (title, tab bar `#nav`, Export / Import / Data file buttons) and `<main id="app">`. Each tab has a view
function `V.<tab>()` that returns HTML, and optionally `CH.<tab>()` that runs after rendering (charts, event
bindings). `render()` redraws the current tab, then `bind()` attaches generic handlers (forms with `data-form`,
inputs with `data-path`, delete buttons with `data-del`, …).

Tabs (`TABS`): dashboard, insights, transactions, receipts, recurring, budget, accounts, debts, goals, retire,
scenarios, settings.

### 3.2 Code map (section banners in `public/index.html`)

| Section | Main functions |
|---|---|
| STATE & MIGRATION | `defaults`, `migrate`, `load`, `save` |
| HELPERS | `localToday`, `fmt` (whole units), `fmt2` (cents), `esc`, `toEUR`, `txEUR`, `shiftMonth`, schedules (`scheduleDate`, `SCHEDULES`), budget month (`cycleOn`, `periodOf`, `periodRange`, `curPeriod`, `monthTx`), `categories(type)` |
| RECURRING | `genRecurring` (creates real transactions when their day arrives), `recMonthly` |
| PLANNING MATHS | `takeHomeEUR`, `surplus`, `project`, `fiCalc`, `emergency`, `sim`, `debtCompare` |
| VIEWS | `V.dashboard`, `V.transactions` (+ `txByDay`, `receiptGroup`, `plainTx`), `V.recurring`, `V.budget`, …, exchange rate (`fetchRate`, `autoRate`, `rateBadge`) |
| INSIGHTS | `periodFacts`, `recurringLeft`, `insights`, `V.insights`, `insCard` |
| CHARTS | plain `<canvas>`: `setupCanvas`, `axes`, `lineChart` |
| RECEIPTS | categoriser (`TAXONOMY`, `PHRASES`, `STORES`, `classify`, `shopDefault`), date (`findReceiptDate`), parser (`parseReceipt`), image prep (`paperBox`, `whitenOutsidePaper`, `flattenLight`, `prepImage`), OCR (`loadTesseract`, `ocrFiles`, `readDateStrips`, `joinParts`), review (`startDraft`, `draftSums`, `draftWarnings`, `saveDraft`), analysis (`rcptItems`, `rcptAnalysis`, `rcptList`, `updateReceipt`) |
| RENDER & EVENTS | `render`, `setPath`, `FORMS`, `bind`, `bindDateInput`, `plausibleDate` |
| AUTO-SAVE TO FILE | File System Access API (desktop Chrome/Edge only): `linkFile`, `writeFile`, `restoreHandle` |

### 3.3 Data model (`state`)
```
v:2, rate (INR per 1 EUR), rateInfo {source, date, fetched}
settings: emMonths, age, retireAge, fiSpend, swr, inflation, grossEur, taxEur, grossInr, taxInr,
          saveTarget (% of income), cycle {mode:'payday'|'calendar', rule, day}
transactions[]: {id, date 'YYYY-MM-DD', type 'income'|'expense', category, desc, amount, cur 'EUR'|'INR', rate, rec?}
recurring[]:    {id, type, category, desc, amount, cur, day, rule, start 'YYYY-MM', end}
skipRec[]:      ids of generated recurring transactions the user deleted (so they are not re-created)
receipts[]:     {id, store, date, cur, rate, total (= paid), itemsTotal, billDiscount,
                 items[{name, qty, price, listPrice?, main, sub}]}
learn:          {items:{normalisedName:{main,sub}}, tokens:{word:{'Main|Sub':count}}}  – categoriser learning
budgets{}, accounts[] {bucket 'Cash'|'Investment'|'Retirement'…}, debts[], goals[], snapshots{}, plan, scenarios[], events[]
```
ID conventions: recurring transaction `rec:<recurringId>:<YYYY-MM>`; receipt category transaction
`rcpt:<receiptId>:<MainCategory>` (one transaction per main category of a receipt).

`migrate()` merges stored data with `defaults()` (shallow for `settings`), so new settings get their defaults.

### 3.4 Key concepts
- **Base currency EUR.** INR amounts convert with the rate stored on each transaction; the current rate is used for
  planning. Rate is fetched automatically (ECB via frankfurter.dev) when older than 12 h, or with the
  "↻ Get latest rate" button. Revolut has no public rate API – ECB is used instead.
- **Budget month = pay cycle.** Salary arrives on the last Thursday and pays for the *next* month. With
  `cycle.mode='payday'`, a budget month runs from payday to the day before the next payday and is named after
  the month it pays for (e.g. "December 2026" = Thu 26 Nov – Wed 30 Dec). All screens use `periodOf(date)`.
  Switchable to calendar months in Settings.
- **Recurring items** become real transactions only on their scheduled day (`genRecurring` runs on every
  `render`). Schedules: fixed day, fixed day moved to the Friday before a weekend, last Thursday, last Friday,
  last working day. Bank holidays are not handled.
- **Dates** use the local calendar date (`localToday`), never `toISOString()` for "today".

---

## 4. Features (what exists and why it behaves the way it does)

### Receipts (the most complex part)
1. **Image prep** (`prepImage`): scale to ~1800 px, find the paper (`paperBox`: columns that are mostly
   paper-white), paint everything outside the paper white per band of rows (`whitenOutsidePaper`, handles tilted
   receipts), enlarge the paper to ~2000 px, greyscale + contrast stretch. Reason: a patterned table cloth behind
   the receipt produced junk characters at the end of every line.
2. **OCR**: tesseract.js in the browser (one worker, page mode 6). Several photos of one long receipt are read in
   file-name order and joined by `joinParts` (fuzzy line matching removes the overlap; lines cut at a photo edge are
   replaced by the clean copy from the next photo).
3. **Parsing** (`parseReceipt`): strips leading OCR specks, takes the right-most valid price on a line (tolerates
   junk after it, rejects "1.04kg" or "€3.49 each"), quantity prefixes ("3 Tesco …"), weighed/fuel detail lines
   ("40.12 L @ 1.749 70.17"), discounts (Clubcard, Lidl Plus, Real Rewards, Value Club, negative lines),
   subtotal (also misspelled, e.g. "Subtotg)"), total, whole-bill discounts after the subtotal (coupons/vouchers).
   If almost all prices have a € sign, a bare number is treated as a misread. Lines it could not read are
   collected in `unread`.
4. **Date** (`findReceiptDate`): many formats (26/11/2026, 12.11.26, 2026-11-05, 26 Nov 2026, Nov 3, 2026,
   03-NOV-26, OCR O→0 and l→1). Prefers a date with a time next to it; ignores expiry/"return by" and future dates.
   If the main pass finds none, `readDateStrips` re-reads the bottom/top strip several ways (light evened out with
   `flattenLight`, white margin added *after* flattening). One consistent answer is used; different answers are
   offered as buttons; nothing found → field left empty and **Save is blocked** until the user enters a date.
5. **Categorising** (`classify`): keyword taxonomy + phrases + shop hint (`STORES` covers Irish supermarkets, fuel
   stations, restaurants, cafés). Restaurants/takeaways put every line under "Eating out"; at fuel stations,
   coffee/deli food goes to "Eating out". User corrections are learned (`state.learn`).
6. **Review screen**: warning box (unread lines, total mismatch, whole-bill discount explanation, missing date,
   uncertain categories); "Whole-bill discount" field; "Will be saved as: €X (exactly what you paid)".
7. **Saving** (`saveDraft`): saved amount = receipt total paid. Whole-bill discounts / surplus are spread over the
   items proportionally (original kept as `listPrice`); a shortfall becomes an "Unread items" line under Other.
   One expense transaction per main category.
8. Saved receipts: date and shop editable (Receipts tab and inside Transactions); their transactions move with them.

### Transactions
Grouped by day (`txByDay`): day row → purchases of that day → for receipts, categories with their items. Open rows
stay open across re-renders (`ui.open`). Income and expense have separate category suggestions
(`INCOME_CATS`, `DEFAULT_CATS`; the suggestion list switches with the Type select).

### Insights
`insights(p)` applies simple rules to the budget month: savings target (default 20 %, "spend at most €X/day"),
categories above the user's 3-month average, categories below it, budgets over/at risk, receipt sub-categories
that went up, most-bought items, eating-out share, fixed costs > 50 % of income, small subscriptions, emergency fund
gap, highest-interest debt, goals funding. Projection for everyday categories = spent so far + usual rest-of-month;
one-off payments are not extrapolated; a new category gives a neutral note. Top 3 suggestions also on the Dashboard.
Shown as guidance, not financial advice.

### Planning tabs (existing before this work)
Accounts, Debts (payoff simulation), Goals & Safety (emergency fund), Retirement / FI (FI number = yearly spending ÷
withdrawal rate; uses the first scenario "Base"), Scenarios (projections with return %, contribution growth,
inflation, life events).

### Phone layout
`@media (max-width:700px)`: compact sticky header, tabs in one swipeable row, two-column forms and tiles, 16 px
inputs (stops iPhone zoom), stacked transaction rows, wide tables scroll inside their card, bottom padding for the
browser bar, "Data file" hidden where the File System Access API is missing.

---

## 5. Development log (what was done, in order)

**27 Nov 2026**
1. Investigated "receipt upload not working". Reproduced with the user's Tesco photo using the real code in
   headless Edge: 0 items. Cause: patterned background → junk after every price; the price pattern required the
   price at the end of the line.
2. Fixed: paper crop + enlargement; right-most-price parsing; Tesco quantity prefix; ignore unsigned prices when
   the receipt uses €; continuation lines ("Mango") used for categorising. Result: 11/11 items, total €40.93.
3. Generalised for any shop: added Transport (Fuel, Car care, Parking) and Eating out categories, Irish shops, fuel
   brands, food chains; receipt type detection from wording; fuel and loyalty-discount formats. Tested with 10
   sample receipts (Lidl, Aldi, Dunnes, SuperValu, Circle K, unknown fuel station, restaurant, McDonald's,
   Starbucks, unknown shop).
4. Added the warning box for anything not read, and a confirmation before saving with unresolved warnings.
   Added `fmt2` (cents) for receipt amounts.
5. Saved amount = exactly what was paid (whole-bill discount field, proportional spreading, "Unread items" line).
6. Several photos per receipt (`ocrFiles`, `joinParts`), "+ Add next photo of this receipt".
7. Found and fixed: tilted receipts lost the price column (crop by "mostly paper-white" columns + per-band
   whitening); OCR specks before "TOTAL" broke total detection (strip leading specks).
8. Receipt date: replaced "default to today" with `findReceiptDate` (formats, scoring), empty field + blocked save
   when no date. Rows are no longer cropped (the date is often the last line).
9. Transactions grouped by day with expandable receipts/categories/items; exchange rate fetched automatically
   (ECB), refresh button, rate source shown. Fixed: a second fetch did not wait for a running one.
10. Saved-receipt date/shop editing (the user's first receipts were saved with the upload date by the old version).
    Parser: misspelled subtotal, "3 items" deposit detail lines.
11. Fixed a real bug: date/month inputs re-rendered the page while the year was still being typed (Chrome reports
    year 0002 after the first digit), losing focus and storing wrong years; the month picker could jump to year
    0002. Now only complete, plausible dates (20xx) are accepted, and the page redraws when the field is left.
12. Date on the Tesco photo: the bottom line touches the photo edge and the paper is grey there, so OCR returned
    nothing. Added `flattenLight` (per-block background normalisation) for date strips and `readDateStrips`.
    Because OCR read the day inconsistently (26 vs 06), different answers are offered as choices instead of
    guessing. Main pass kept on the proven global contrast stretch (flattening hurt item lines).
13. Income categories (salary, bonus, business income, cashback, prize money, insurance payout, …) separate from
    expense categories. Fixed a real bug: the rate field (`step=0.01 min=0.0001`) made the Add-transaction form
    invalid for normal rates, silently blocking every new transaction.
14. Recurring items: confirmed they appear only on their day; now generated on every render (page left open) and
    using the local date instead of UTC.
15. Pay-cycle budget months (payday = last Thursday, INR and EUR both), flexible recurring schedules, Settings card.
16. Insights tab + Dashboard top suggestions. Fixed during testing: one-off payments were extrapolated, and an early
    big shop overstated the month (now "spent + usual rest-of-month").

**30 Nov 2026**
17. Explained FI and Scenarios to the user (no code change).
18. Put the project under git: `.gitignore` (photos, data, backups, credentials), scanned for personal data.
19. Private GitHub repo, repo-only SSH deploy key, GitHub host key verified against GitHub's published fingerprint,
    first push.
20. Firebase project created by the user; service-account key stored as the GitHub secret `FIREBASE_SERVICE_ACCOUNT`.
21. Added `firebase.json`, `.firebaserc`, `.github/workflows/deploy.yml` (official
    `FirebaseExtended/action-hosting-deploy`). Site live.
22. **Incident:** the first config published the repository root, so `/.git/config`, `/.git/HEAD`, `/.git/index` and
    the workflow file were publicly readable for about 4–5 minutes. Fixed by moving the app to `public/`, publishing
    only `public/`, and `persist-credentials: false` on checkout. Verified those paths return 404. The commit e-mail
    in the git history may have been readable during that window. Lesson: rule 4 in section 2.
23. Phone layout from a phone screenshot (header filled the whole first screen). Tested at exactly 390 px via an
    iframe (headless Edge cannot go below ~477 px wide), plus desktop width; all tabs render; pushed and verified live.

---

## 6. How to test (no build tools needed)

- Open `public/index.html` directly in Chrome/Edge (file://) or the live site. Data is per browser; use a separate
  browser profile for testing so the user's real data is never touched.
- What was used so far: a copy of the page with a test `<script>` appended before `</body>` that seeds sample
  `state`, calls the app's own functions (`parseReceipt`, `findReceiptDate`, `insights`, `render`, …) and writes the
  results to a downloaded text file; run with headless Edge
  (`msedge --headless=new --allow-file-access-from-files --user-data-dir=<temp profile> file:///…`).
  Screenshots: `--screenshot`; phone width via an `<iframe style="width:390px">` because headless windows have a
  minimum width.
- Always check: every tab renders without the "Error:" card at desktop and 390 px width; receipt parsing on sample
  texts still matches totals; the Tesco photo still gives 11 items / €40.93 (photo is not in the repo – ask the user).
- After a deploy: the live page equals `public/index.html`, and `/.git/config`, `/firebase.json`,
  `/.github/workflows/deploy.yml` return 404.

---

## 7. Open items and ideas (agreed or suggested, not done)

1. **Phone data is separate from PC data.** Planned: Google Drive sync (sign in with Google, store the data file
   in the user's own Drive app-data folder, merge by item id, keep a backup). Needs an OAuth client in the same
   Firebase/Google Cloud project; authorised origin = the live site.
2. **Install as an app (PWA):** web manifest, icon, service worker for offline use.
3. Further phone layout polish (the user will send screenshots).
4. Branch previews (Firebase preview channels) so changes can be checked before going live; protect `main`.
5. Split the single file into HTML/CSS/JS modules and add small automated tests.
6. Possibly wrap as Android/iOS app (Capacitor) later. A backend only if multi-user or real-time sync is needed
   (then: security rules, privacy policy, GDPR).
7. Decisions pending with the user: stop automatic rate refresh after a manual rate entry; switch the commit e-mail
   to the GitHub no-reply address (would need a history rewrite + force push – only with the user's approval).
8. Known limits: bank holidays in schedules; OCR quality depends on the photo (plain background, whole receipt
   including the bottom line, flat, good light); taxes/fees not modelled in projections.
