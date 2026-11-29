# Spec: CoinVoy daily, weekly and monthly spend
From: [intent.md](./intent.md) (Arnav, CV-8235). Ticket: CV-2258. Status: ready for engineering review.
Skills applied: none.
Mockups: [CoinVoy v1 screens (Claude Design canvas)](https://claude.ai/artifact/FbFtCJtGCYqhgyokiAojh6).

## Summary
CoinVoy is a phone app that opens to three spending totals: **today**, **week to date** and **month to date**.
The totals cover all of my linked bank and card accounts, pulled through Plaid.

**Codebase decision: keep and restructure, don't start over.**

The existing `backend/` (Express, TypeScript, Mongoose, Plaid SDK) is the right stack and already has the
skeleton: register and login, link-token creation, public-token exchange, and a draft summary calculation.
What it gets wrong is fixable in place:
- Plaid tokens are stored in plain text inside the user document.
- Every request makes live `transactionsGet` calls, with no stored copy.
- The summary has no route and starts weeks on Sunday.
- Only US banks are allowed.
- The JWT secret has a hard-coded fallback.
- `node_modules/` is committed.

A new Expo app goes in `mobile/` next to `backend/`.

## Requirements

### Totals
- **R1.** The home screen shows three totals: Today, Week to date (Monday 00:00 to now) and Month to date (the 1st 00:00 to now).
  Period boundaries use the phone's IANA time zone, which the app sends with every summary request.
- **R2.** A transaction counts toward a period by its **effective date**: Plaid `authorized_date`, falling back to `date` when that is null.
- **R3.** Every transaction counts as spend **except** these:
  - **Credit card payments and loan payments:** `personal_finance_category.primary` = `LOAN_PAYMENTS`, on both the bank side and the card side.
  - **Income:** primary = `INCOME`.
  - **All incoming transfers:** primary = `TRANSFER_IN`. Money received, such as a friend paying me back, never lowers the totals.
  - **Outgoing transfers to my own savings or investments:** detailed = `TRANSFER_OUT_SAVINGS`, `TRANSFER_OUT_ACCOUNT_TRANSFER`
    or `TRANSFER_OUT_INVESTMENT_AND_RETIREMENT_FUNDS`.
  - **Internal transfers (R3a):** any outflow matched to an inflow on another of my linked accounts, whatever its category.

  Other outgoing transfers **count**. That covers Interac e-Transfers to other people (`TRANSFER_OUT_OTHER_TRANSFER_OUT`)
  and ATM cash withdrawals (`TRANSFER_OUT_WITHDRAWAL`).
- **R3a.** An outflow (amount > 0) on one account and an inflow (amount < 0) on a different account I own form an
  **internal transfer pair** when all of these hold:
  - the absolute amounts and currency are equal;
  - the effective dates are no more than 3 days apart;
  - neither side is already paired.

  Both sides are excluded. If several candidates exist, the closest dates win, then the earliest `transactionId`.
  The pair is re-checked on every sync, because the other side often arrives a day or two later.
  This also catches credit card payments that Plaid mislabels as `TRANSFER_OUT`.
- **R4.** Refunds are spend transactions with a negative amount (Plaid convention: positive means money out).
  They reduce the total of the period of their own effective date. No refund is ever matched back to the original purchase's date.
- **R5.** Pending transactions count. When a pending transaction posts, Plaid's `/transactions/sync` removes the pending row
  and adds a posted row with `pending_transaction_id` set. The store applies both in one sync, so the purchase is counted exactly once.
  A pending row that disappears without a replacement (a cancelled hold) stops counting.
- **R6.** Totals are grouped by currency (`iso_currency_code`, falling back to `unofficial_currency_code`).
  If the selected accounts hold one currency, the app shows one figure per period. If they hold several,
  it shows one figure per currency per period. There is no conversion.
- **R7.** Totals are computed in integer minor units (cents) and shown to 2 decimals with the currency symbol.
  "CA$" and "US$" are used only when several currencies are on screen.
- **R8.** No YTD, budget, category, chart, notification, manual-transaction or export features ship in v1.

### Accounts
- **R9.** By default the totals cover **all** linked accounts.
  An account picker (multi-select, with an "All accounts" option) narrows the set.
- **R10.** The selection is saved on the server as `selectedAccountIds`, where `null` means "all".
  An account linked later is therefore included automatically while "All accounts" is selected.
  The selection survives reinstalling the app.
- **R11.** Linking supports Canadian and US institutions (`country_codes: ['CA', 'US']`) and requests only `transactions`.
- **R12.** Linking refuses to create an Item when a new account's institution **and** `mask` match an account I already have,
  and says why (see concern 4). This protects the Trial plan's 10-Item cap.

### Freshness and failure
- **R13.** Plaid data is stored in MongoDB and refreshed with `/transactions/sync` and a stored cursor per Item.
  A refresh runs on app open, on return to the foreground (at most once every 5 minutes) and on pull-to-refresh.
  Right after a bank is linked, Plaid may not have transactions ready yet (`transactions_update_status` = `NOT_READY`).
  With no webhooks in v1, the app shows "Fetching your transactions…" and re-runs sync every 10 seconds for up to 2 minutes,
  until the status reaches `INITIAL_UPDATE_COMPLETE`.
- **R14.** The app shows the last computed totals immediately, then updates them after sync.
  It shows "Updated <relative time>" under the totals.
  The cache is the last `/summary` response only (three totals per currency, `asOf`, Item statuses), stored on the device
  with no transactions, merchants or account numbers. It is deleted on logout.
- **R15.** If any Item in the selection needs re-authentication (sync fails with `ITEM_LOGIN_REQUIRED`,
  or `/item/get` shows a `consent_expiration_time` within 7 days), the home screen shows a "Reconnect <institution>" banner.
  Tapping the banner opens Plaid Link in **update mode** for that Item. It never opens a fresh link.
  While the banner is up, the totals stay visible and are marked "Out of date".
- **R16.** If sync fails for other reasons (network, Plaid outage, cold start time-out), the app keeps the last totals,
  marks them out of date and retries on the next trigger. It shows no blocking error.

### Identity and security
- **R17.** Email and password sign-up and login. Sign-up is gated by an invite code held in an environment variable (see concern 1).
- **R18.** After the first login, the app unlocks with Face ID (or Android biometrics).
  The device passcode is the fallback. If both fail, it falls back to email and password.
- **R19.** Plaid access tokens are encrypted with AES-256-GCM before storage. They are decrypted only in memory,
  just before a Plaid call, and never returned by any endpoint or logged.
- **R20.** The phone stores only the refresh token, in the Keychain via `expo-secure-store` with `requireAuthentication: true`,
  so reading it needs a biometric check. The short-lived access token stays in memory only.
  The refresh token is read once per unlock and then kept in memory until the app goes to the background.
  Each rotated token is written back to the Keychain, so Face ID prompts once per app open, not on every 15-minute refresh.
- **R21.** The server refuses to start if any required secret is missing. No fallbacks.
- **R22.** Login, register and refresh are rate-limited (5 a minute per IP and email).

### Operations and hygiene
- **R23.** `GET /health` returns `200 {"ok":true}` without authentication, a database call or a Plaid call.
- **R24.** `node_modules/` and `dist/` are removed from git and added to `.gitignore`.
- **R25.** The backend has unit tests for spend classification, period boundaries and sync application.
  It has an integration test against Plaid Sandbox.

## Design

### Repository layout
```diff
 CoinVoy/
+├── mobile/                      # new Expo (React Native) app
 ├── backend/
-│   ├── node_modules/            # untracked (R24)
 │   └── src/
-│       ├── controllers/         # replaced by modules/
-│       ├── services/plaid.service.ts
-│       ├── models/user.model.ts
+│       ├── config/env.ts        # validated env, fail fast (R21)
+│       ├── lib/crypto.ts        # AES-256-GCM token envelope (R19)
+│       ├── lib/money.ts         # float → integer cents
+│       ├── lib/periods.ts       # today/WTD/MTD boundaries for a time zone
+│       ├── modules/auth/        # register, login, refresh, logout
+│       ├── modules/plaid/       # link tokens, item exchange, plaid client
+│       ├── modules/sync/        # /transactions/sync loop + apply
+│       ├── modules/summary/     # classification + aggregation
+│       ├── modules/accounts/    # list accounts, preferences
+│       ├── models/              # user, item, account, transaction, refreshToken
 │       └── index.ts
 └── docs/
     ├── intent.md
+    └── spec.md
```
`moment` is replaced with `luxon` for time-zone-aware boundaries, and `zod` validates request bodies.

### Data model (MongoDB Atlas)
The Plaid Items move out of the user document into their own collection, so each Item can carry its own cursor, status and encrypted token.

| Collection | Key fields | Indexes |
| :---- | :---- | :---- |
| `users` | `email`, `passwordHash`, `name`, `selectedAccountIds: string[] \| null` | `email` unique |
| `plaidItems` | `userId`, `itemId`, `institutionId`, `institutionName`, `accessToken: {v, iv, tag, ct}`, `cursor`, `status: active \| login_required \| error`, `lastSyncedAt`, `syncLockUntil` | `itemId` unique, `userId` |
| `accounts` | `userId`, `itemId`, `accountId`, `name`, `mask`, `type`, `subtype`, `currency` | `accountId` unique, `userId` |
| `transactions` | `userId`, `accountId`, `transactionId`, `pendingTransactionId`, `pending`, `amountMinor` (int), `currency`, `authorizedDate`, `date`, `effectiveDate`, `pfcPrimary`, `pfcDetailed`, `merchantName`, `transferPairId`, `countsAsSpend` | `transactionId` unique, `{userId, effectiveDate}`, `{userId, amountMinor, transferPairId}` |
| `refreshTokens` | `userId`, `tokenHash` (SHA-256), `expiresAt`, `revokedAt`, `replacedBy` | `tokenHash` unique, TTL on `expiresAt` |

`countsAsSpend` and `effectiveDate` are worked out when a transaction is written, so a summary is a single indexed aggregation.
`countsAsSpend` is recomputed whenever `transferPairId` changes (R3a).

### Plaid token encryption
```text
encrypt(token):  iv = random 12 bytes
                 ct, tag = AES-256-GCM(key = TOKEN_ENC_KEY_v{n}, iv, token, aad = itemId)
                 store {v: n, iv, tag, ct}
decrypt(doc):    key = TOKEN_ENC_KEY_v{doc.v}; verify tag; return token
```
- The key version `v` allows key rotation.
- Using `itemId` as additional authenticated data stops a ciphertext from being copied onto another Item.
- The key lives only in Koyeb environment variables. MongoDB Atlas never sees it.

### API
All routes are under `/api`. Everything except health, auth and the Plaid webhook (not used in v1) needs `Authorization: Bearer <access JWT>`.

| Method and path | Purpose |
| :---- | :---- |
| `GET /health` | Liveness for the uptime pinger (R23). |
| `POST /auth/register` | `{email, password, name, inviteCode}`. Returns 403 without a valid code. |
| `POST /auth/login` | Returns a 15-minute access JWT and a 90-day refresh token. |
| `POST /auth/refresh` | Rotates the refresh token. If a revoked token is reused, every token for that user is revoked. |
| `POST /auth/logout` | Revokes the refresh token. |
| `POST /plaid/link-token` | `{itemId?}`. Without `itemId` it creates a new-link token (CA, US; `transactions`). With `itemId` it creates an update-mode token for that Item. |
| `POST /plaid/items` | `{publicToken, metadata}`. Runs the duplicate check (R12), exchanges the token, encrypts it, stores the Item and its accounts, then runs the first sync. |
| `POST /sync` | Syncs every Item I own. Returns `[{itemId, status, lastSyncedAt}]`. |
| `GET /accounts` | Accounts with institution, mask, currency and Item status. |
| `PUT /me/preferences` | `{selectedAccountIds: string[] \| null}`. |
| `GET /summary?tz=America/Toronto` | Uses saved preferences. Returns `{asOf, stale, periods: {today, week, month}: [{currency, amountMinor}], items: [{itemId, institutionName, status}]}`. |

### Sync algorithm
```text
syncItem(item)
  if not acquireLock(item, 60s): return            # one sync per Item at a time
  cursor = item.cursor
  loop
    res = plaid.transactionsSync(token, cursor, count = 500)
    buffer added / modified / removed
    cursor = res.next_cursor
    until not res.has_more
  on TRANSACTIONS_SYNC_MUTATION_DURING_PAGINATION: discard buffer, restart from item.cursor
  on ITEM_LOGIN_REQUIRED: item.status = login_required; release; return
  after success: if plaid.itemGet(token).consent_expiration_time < now + 7d: item.status = login_required
  in one Mongo transaction:
    upsert added + modified (compute effectiveDate, countsAsSpend, amountMinor)
    delete removed
    item.cursor = cursor; item.lastSyncedAt = now; item.status = active
  matchTransfers(userId, since = today - 10d)        # R3a, across all my Items
  release lock

matchTransfers(userId, since)
  unpair any pair where either side was removed or its amount changed
  for each unpaired outflow since `since`, oldest first:
    candidates = unpaired inflows, other account, same currency, same |amountMinor|, effective dates ≤ 3 days apart
    pick the closest date (tie: lowest transactionId); set transferPairId on both
  recompute countsAsSpend for every row touched
```
The cursor is saved only together with the writes it describes, so a crash mid-sync re-reads the same pages instead of skipping them.

### Summary aggregation
```text
bounds = periods(tz, now)        # luxon: startOf('day'), startOf('week') (ISO, Monday), startOf('month')
match  userId, countsAsSpend = true, accountId in selection,
       effectiveDate between bounds.monthStart and bounds.today
       (and bounds.weekStart when the week started last month)
group  by currency, summing amountMinor into today / week / month buckets
stale  = any selected Item has status != active, or lastSyncedAt older than 24h
```
Plaid dates are calendar dates (the bank's day), so they are compared as `YYYY-MM-DD` strings against the boundaries in my time zone (see concern 6).

### Mobile app (`mobile/`)
- Expo with an EAS **development build**. Expo Go can't run Plaid's native module.
- Libraries: `react-native-plaid-link-sdk`, `expo-secure-store`, `expo-local-authentication`, `expo-router`, TanStack Query.
- iOS first; Android builds from the same code and is tested before release, without its own polish.

```text
<RootLayout>
  <LockGate>                         # Face ID → read refresh token → /auth/refresh
    (auth)/welcome                   # Login | Sign up (UI.png screen 1)
    (auth)/signup                    # name, email, password, confirm, invite code (screen 2 + invite code)
    (auth)/login
    (app)/home                       # three totals (screen 3), reworked
      <ReconnectBanner/>             # R15
      <AccountScopeButton/>          # "All accounts ▾" → picker
      <PeriodCard period=today|week|month/>   # one row per currency (R6)
      <UpdatedAt stale/>             # R14
    (app)/accounts                   # multi-select picker (screen 4), reworked
      <AllAccountsToggle/>
      <AccountRow institution mask currency checked/>
      <LinkBankButton/>              # new link (R11, R12)
```
Data flow on open: unlock, then show the cached `/summary`, then `POST /sync`, then fetch `/summary` again.
If the backend is cold-starting, the cached totals stay on screen, marked out of date.

### UI changes from UI.png
UI.png predates the intent. Mockups of every changed screen are on the
[CoinVoy v1 screens canvas](https://claude.ai/artifact/FbFtCJtGCYqhgyokiAojh6):
home (all accounts, reconnect banner, two currencies, out of date), account picker, no-banks empty state, Face ID unlock, and sign-up with invite code.
The changes are:
- **Account screen:** single-select with a "Default" badge becomes a multi-select with an "All accounts" row at the top.
- **Home header:** the single-account card becomes an "All accounts ▾" or "2 of 4 accounts ▾" scope button.
- **Period cards:** gain a second line per extra currency.
- **New states:** reconnect banner, "Out of date" and "Updated 5 min ago" labels, and an empty state (no banks linked yet).
- **Sign-up:** gains an invite-code field.

### Deployment
- **Backend:** Koyeb free instance, Washington D.C. region. Deployed from `backend/` on push to `main`.
- **Database:** MongoDB Atlas M0, in the AWS region closest to Koyeb.
- **Keep-alive:** UptimeRobot (free) calls `GET /health` every 10 minutes. The free instance otherwise scales to zero after an hour idle.
  This was raised after intent.md merged, so it's a design addition (see concern 7).
- **Environment variables:**

  | Variable | Notes |
  | :---- | :---- |
  | `MONGODB_URI` | Atlas connection string. |
  | `JWT_SECRET` | Signs access tokens. |
  | `TOKEN_ENC_KEY_V1` | 32-byte base64 key for Plaid token encryption. |
  | `PLAID_CLIENT_ID`, `PLAID_SECRET`, `PLAID_ENV` | Plaid credentials; `sandbox`, then `production` on the Trial plan. |
  | `REGISTRATION_INVITE_CODE` | Gates sign-up (R17). |

### Delivery plan
1. **Hygiene:** untrack `node_modules`, add env validation, remove the JWT fallback (R21, R24).
2. **Backend core, against Sandbox:** models, encryption, link and exchange, sync, summary, tests (R1–R7, R11–R13, R19, R25).
3. **Auth hardening:** refresh tokens, invite code, rate limits (R17, R20, R22).
4. **Mobile app:** screens, Plaid Link, account picker, Face ID, banners (R9, R10, R14–R16, R18).
5. **Deploy:** Koyeb, Atlas, the pinger (R23).
6. **Go live (after the proof of concept):** switch to Plaid production on the Trial plan and link the real accounts.
   Blocked on concerns 8 and 9.

#### Proof of concept (the v1 finish line)
Steps 1–5 deliver a proof of concept on **Plaid Sandbox**. It is done when all of these work end to end against the deployed Koyeb backend,
from a development build on the iOS Simulator (or my iPhone on a free 7-day install):
1. Sign up with the invite code, log in, then unlock with Face ID on reopening (the Simulator's enrolled-face option).
2. Link a Sandbox non-OAuth test bank (for example "First Platypus Bank", `user_good` / `pass_good`) through Plaid Link.
   Use a Sandbox custom user, or `/sandbox/transactions/create`, to seed transactions with today's dates, including:
   - a pending charge that later posts;
   - a refund;
   - a credit card payment;
   - an e-Transfer and an ATM withdrawal;
   - a transfer between two linked accounts;
   - a USD account.
3. The home screen shows correct Today, Week-to-date and Month-to-date totals per currency for those transactions (R1–R7, R3a).
4. The account picker narrows the totals, and the choice survives an app reinstall.
5. `/sandbox/item/reset_login` puts the Item into `ITEM_LOGIN_REQUIRED`. The reconnect banner appears,
   and update mode fixes it without using a new Item.
6. Linking the same Sandbox bank account a second time is refused.

R11's Canada and US setting stays on, but Canadian coverage is unverified until step 6 (concern 9).

### Test plan
| Case | Expectation |
| :---- | :---- |
| Purchase authorized Sun 23:30, posted Tue | Counts in last week's total, not this week's. |
| Pending $40 gas hold posts at $52.10 | Today shows $52.10, not $92.10. |
| Pending hold cancelled | Drops out of the totals. |
| Credit card payment from Scotiabank to Amex | Counted on neither side. |
| Card payment Plaid labels `TRANSFER_OUT`, with the Amex credit arriving 2 days later | Counts until the credit arrives, then both sides drop out (R3a). |
| $1,800 Interac e-Transfer to the landlord | Counts as spend. |
| $100 ATM withdrawal | Counts as spend. |
| $500 chequing → savings, both linked | Excluded (detailed category or pair). |
| $500 chequing → savings at an unlinked bank, labelled `TRANSFER_OUT_OTHER_TRANSFER_OUT` | Counts as spend (concern 3). |
| $40 e-Transfer received from a friend | Excluded; does not lower the totals. |
| Two $50 outflows and one $50 inflow on the same day | Only one outflow is paired; the other counts. |
| Refund on the 3rd for a purchase on the 28th | The current month total drops by the refund. Last month is unchanged. |
| CAD and USD accounts both selected | Two rows per period, no conversion. |
| `selectedAccountIds = null`, then a new bank linked | The new accounts are included. |
| Same Scotiabank account linked twice | The second link is refused before the token exchange. |
| Item returns `ITEM_LOGIN_REQUIRED` | Banner shows, totals are marked out of date, and update mode reuses the same `itemId`. |
| Sync interrupted between pages | The next sync resumes from the saved cursor with no duplicates. |
| Missing `TOKEN_ENC_KEY_V1` | The server exits at startup. |

## How each constraint in the intent is met
| Constraint | Met by |
| :---- | :---- |
| Plaid tokens only on the backend, AES-256-GCM, key separate from the database | R19 and the token-encryption design. The key is in Koyeb environment variables; Atlas holds only ciphertext. |
| The phone never holds a Plaid token, only the login session in the Keychain | R20. No endpoint returns an access token; the link-token and public-token flows don't expose one. |
| Plaid secret and encryption key only in host environment variables | R21 (fail fast, no fallbacks). `.env` is gitignored, and `git log` shows it was never committed. |
| Read-only Transactions product only | R11: link tokens request only `transactions`. No Auth, Transfer or payment products. |
| Email and password once, then Face ID | R17, R18 and R20. Face ID gates the Keychain read of the refresh token. |
| Reconnect banner, saved totals marked out of date | R15 and R16. |
| 10-Item cap: reconnect in update mode, refuse duplicate links | R15 (update mode only) and R12 (duplicate check). R12 narrows the rule to institution plus account mask (concern 4). |
| (Implied by "the phone holds only the login session") | R14 caches the last totals on the device. Read literally, that breaks the constraint. Concern 12 argues the constraint is about credentials, not totals. |

## Open questions from the intent
- **What does v2 sharing look like?** Not answered. The data model is already per-user, so separate accounts for friends need no schema change.
  Shared views would need a new design. Carried forward.
- **v2 outgrows the Trial plan's 10 Items.** Not answered. Each friend uses at least one Item, so v2 needs full Plaid Production (paid)
  and probably a company entity for Plaid's application. Carried forward as concern 2.

## Areas of concern
1. **"Keep sign-up" conflicts with "just me" and the 10-Item cap.** The backend is on the public internet.
   With open sign-up, anyone who finds it can register and link banks, and every Item they link uses up one of my 10 permanently.
   I can't keep open sign-up and protect the cap at the same time.
   Proposal: keep the sign-up screen but require `REGISTRATION_INVITE_CODE` (R17). Owner: product (Arnav).
2. **v2 sharing can't fit on the Trial plan.** It allows 10 Items in total across all users, and freed slots never come back.
   Owner: product (Arnav).
3. **"Only real purchases" vs. "exclude transfers" (decided).** In Canada, Interac e-Transfers often pay rent or people,
   and ATM withdrawals become cash spending. Plaid tags both as `TRANSFER_OUT`, so excluding all transfers would hide them.
   Decision: outgoing transfers count unless they go to my own savings or investments by category, or pair with an inflow
   on another linked account (R3, R3a). Incoming transfers never count.
   Remaining gaps:
   - A transfer to my own account at an **unlinked** institution, or one Plaid tags generically, counts as spend.
     Mitigation: link every account I move money between. A per-transaction override is a v2 candidate.
   - Pairing can mis-match two unrelated same-amount transactions within 3 days, for example a $50 e-Transfer out and a $50 refund in.
     The amount, currency and different-account checks make this rare, but not impossible.
   - Cash spending is counted when it's withdrawn, not when it's spent.

   Owner: product (Arnav).
4. **"Refuse to link an institution already linked" is too broad.** It would block a legitimate second login at the same bank,
   such as personal and business Scotiabank logins. R12 instead refuses only when institution **and** account mask match,
   which is the case that actually wastes a slot. Owner: product (Arnav).
5. **"Past periods never change" can't be strictly guaranteed.** A purchase made yesterday that first appears today
   (late authorization data) raises yesterday's figure after the fact. So does a pending charge that posts for a different amount.
   R4 keeps refunds from being back-dated, which was the intent's concern. v1 shows no history, so the drift is invisible
   unless a late item crosses a period boundary. Owner: engineering.
6. **Day boundaries are only as precise as Plaid's dates.** `authorized_date` and `date` are calendar dates in the bank's day,
   and `authorized_datetime` is often empty. A purchase near midnight, or made while travelling across time zones,
   can land in the neighbouring day. Owner: engineering.
7. **Koyeb keep-alive is unverified against Koyeb's terms.** Pinging a free instance to stop it scaling to zero may break Koyeb's fair-use terms.
   I haven't checked them. If it's not allowed, the options are a cold start after an idle hour (R14 and R16 hide it behind cached totals)
   or Koyeb's smallest paid instance. Owner: engineering.
8. **"Free" probably doesn't cover running the app on an iPhone long term (decided: deferred past the proof of concept).**
   Plaid's SDK needs an EAS development build, not Expo Go. Installing on a physical iPhone with a free Apple ID expires after 7 days.
   A stable install needs the Apple Developer Program (US$99 a year). I believe these Apple terms are current but haven't re-checked them.
   Plaid's OAuth banks may also need a universal-link redirect, which needs the paid account.
   Decision: v1's goal is a **proof of concept that works end to end on Plaid Sandbox data** (see "Proof of concept" under the delivery plan).
   That needs no Apple Developer account:
   - The iOS Simulator runs development builds with no Apple account.
   - A free Apple ID can install on my phone for 7 days at a time.
   - Sandbox's non-OAuth test banks need no redirect.

   Revisit before going live with real accounts. Owner: product (Arnav).
9. **Canadian coverage is unconfirmed.** That Scotiabank and Amex Canada work through Plaid on the Trial plan is assumed, not tested.
   The Trial plan terms come from search summaries; Plaid's help pages blocked direct reading.
   Confirm both institutions in Sandbox and in the Trial dashboard before step 6 of the delivery plan.
   Also confirm that the Trial plan counts an Item when the public token is exchanged, not when Link completes.
   If Plaid counts it at Link completion, R12's check runs too late to protect a slot. Owner: engineering.
10. **Data residency.** Koyeb's free regions are Washington D.C. and Frankfurt, so Canadian banking data is stored and processed outside Canada.
    That's acceptable for one personal user. Before v2 opens to friends, check Canada's privacy law (PIPEDA) obligations. Owner: product (Arnav).
11. **Mismatch between UI.png and the intent.** The mockup's single-select "Default" account and the Name field predate the intent.
    The spec keeps Name (stored, not yet displayed) and replaces "Default" with the multi-select picker.
    Updated mockups are on the canvas linked under "UI changes from UI.png". They need your sign-off before the mobile build (step 4).
    Owner: product (Arnav).
12. **Cached totals vs. "the phone holds only the login session".** R14 and R16 need the last totals on the device,
    or the app shows a spinner during every cold start. I read the intent's constraint as protecting Plaid tokens and credentials,
    not three totals, so R14 allows a summary-only cache that is deleted on logout. If the constraint is meant literally,
    drop the cache and accept a blank screen until sync finishes. Owner: product (Arnav).
13. **Face ID fallback and re-enrolment are unverified.** I haven't confirmed that `expo-secure-store`'s `requireAuthentication`
    allows the device passcode as a fallback. If it's biometrics-only, R18's passcode fallback can't unlock the refresh token,
    and the user drops to email and password. Changing enrolled faces may also invalidate the stored token, forcing a fresh login.
    Both are acceptable, but they must be tested on a device. Owner: engineering.
