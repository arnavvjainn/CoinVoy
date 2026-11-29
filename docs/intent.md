# Intent: CoinVoy daily, weekly and monthly spend
Author: Arnav. Ticket: CV-8235. Status: draft.

## Problem
Bank and card apps list transactions one by one, per account. None of them answer
"how much have I spent today, this week, this month?" at a glance, across all my accounts.

## Proposed outcome
A native phone app (iOS first, Android through the same Expo codebase) that opens to three totals:

- **Today**: purchases made today.
- **Week to date**: Monday through today.
- **Month to date**: the 1st through today.

Periods use the phone's local time zone.

The default view is **All accounts**. A dropdown chooses which linked accounts to include,
and the selection is saved in the backend. When the selected accounts hold more than one
currency, the app shows one total per currency with no conversion.

**What counts as spend:**
- Only real purchases count. Transfers between my own accounts and credit card payments are excluded.
- Refunds reduce the total of the period they land in. Past periods never change.
- Pending purchases count immediately. When one posts, it replaces its pending entry and is not counted twice.
- A purchase is dated by when it was made (Plaid `authorized_date`, falling back to `date`), not when it posted.

**Out of scope for v1:** budgets, category breakdowns, charts, notifications,
manual transactions, export.

## Affected users and systems
- **Users:** only me in v1. Sign-up and login stay. v2 will gradually open it up to friends.
- **Mobile app:** React Native (Expo).
- **Backend:** the existing Express/TypeScript service in `backend/`, hosted on the Koyeb free tier
  (one instance, 512 MB RAM, 0.1 vCPU, Washington D.C. region). The free instance scales to zero
  after an hour without traffic, so the first open after a quiet hour has a cold start.
- **Database:** MongoDB Atlas free tier.
- **Plaid:**
  - Transactions product, Canada and US institutions.
  - Data is kept in MongoDB and refreshed with `/transactions/sync` when the app opens.
  - Sandbox first, then Plaid's **Trial plan** for my real accounts. Limited Production closed to
    new US/Canada sign-ups on 2026-04-15, and Trial replaced it. Trial is open to US and Canadian developers,
    includes Transactions, has no cap on API calls, and allows up to 10 Items (bank logins) in production.

## Constraints
- Plaid access tokens live only on the backend, encrypted at rest (AES-256-GCM, key held in an environment variable separate from the database).
- The phone never holds a Plaid token. It holds only the login session, stored in the iOS Keychain (Expo SecureStore).
- The Plaid client secret and encryption key live only in host environment variables, never in the repo.
- Only Plaid's read-only Transactions product is requested. No money movement.
- Email and password login once, then Face ID unlock after that.
- When a bank connection needs re-authentication, show a "Reconnect" banner that opens Plaid's re-link flow. Meanwhile keep showing saved totals, marked as out of date.
- The Trial plan's 10-Item cap never frees up: removing an Item or linking the same bank twice still uses a slot.
  - Reconnecting must use Plaid Link **update mode** on the existing Item, never a fresh link.
  - The app must refuse to link an institution that is already linked.

## Open questions
- What does v2 sharing with friends look like (separate accounts only, or any shared views)?
  v2 will also outgrow the Trial plan's 10 Items and need full Plaid Production.
