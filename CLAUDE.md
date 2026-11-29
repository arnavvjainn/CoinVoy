# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CoinVoy is a personal phone app showing spend for today, week-to-date (from Monday) and month-to-date (from the 1st)
across linked bank accounts, using Plaid.

**`docs/spec.md` is the source of truth.** Read it before changing behaviour. It holds numbered requirements (R1…), the target
design, a test plan and the areas of concern. `docs/intent.md` is the why behind it.

v1 is a proof of concept on **Plaid Sandbox**; the finish line is spelled out under "Proof of concept" in the spec.
Mockups live on a Claude Design canvas (https://claude.ai/artifact/FbFtCJtGCYqhgyokiAojh6). The PNGs in `docs/ui/` are
renders of it for the README and must be re-rendered if the canvas changes.

## Current code vs. the spec

`backend/` predates the spec. The spec keeps the stack but restructures it. Expect these gaps until the work lands:

- **Plaid tokens:** Items, including **plain-text** access tokens, are embedded in the `User` document (`models/user.model.ts`).
  The spec moves them to their own collections with AES-256-GCM encryption.
- **Transactions:** fetched live with `transactionsGet` on every request. The spec stores them and uses `/transactions/sync` with a cursor.
- **Summary:** `PlaidController.getTransactionSummary` exists but has **no route**. It uses `moment` with **Sunday** week starts
  and includes YTD. The spec wants Monday starts, time-zone-aware boundaries and no YTD.
- **Countries:** `plaid.service.ts` allows `CountryCode.Us` only. The spec wants CA and US.
- **JWT secret:** auth falls back to the literal `'your-secret-key'` when `JWT_SECRET` is unset. The spec requires fail-fast env validation.
- **`node_modules`:** `backend/node_modules/` is committed to git. The spec says to untrack it.
- **Mobile app:** `mobile/` (Expo) is planned and doesn't exist yet.

## Backend

```bash
cd backend
npm install
npm run dev      # ts-node-dev with respawn, runs src/index.ts
npm run build    # tsc → dist/
npm start        # node dist/index.js
npm test         # jest
npx jest path/to/file.test.ts -t "test name"   # single test
```

- **Tests:** none exist yet, and there is no Jest config. `ts-jest` is installed but needs a config (`npx ts-jest config:init`) before TS tests run.
- **Linting:** none configured.
- **Env** (`backend/.env`, gitignored, never committed): `PORT`, `MONGODB_URI`, `JWT_SECRET`, `PLAID_CLIENT_ID`, `PLAID_SECRET`, `PLAID_ENV` (`sandbox`).

Request flow:
- `src/index.ts` wires every route by hand to controller-class methods with `.bind(...)`.
- `authMiddleware` verifies the `Bearer` JWT and sets `req.user.userId`; controllers read it via `(req as any).user`.
- Controllers call `PlaidService`, a thin wrapper around the Plaid SDK client, which is configured from env at import time.

Plaid amount convention: **positive = money out**, negative = money in (refunds, credits). The spec's spend rules (R3, R3a) depend on it.

## Workflow

- **`main` is protected.** Changes go through PRs only, merged by **squash only**, with the PR title as the whole commit message. Don't push to `main`.
- **Tickets** live on the Notion "Master Board" (Board = CoinVoy).
  - A ticket ID is `CV-` plus the last 4 **numeric digits** of the card's page ID. For example, page `…87ecd0a5fb82bd35` gives `CV-8235`.
  - The Notion MCP can't read the `Ticket` formula, so work the ID out from the page ID.
- **Per ticket:**
  - Branch name: the ticket ID alone, e.g. `CV-2258`.
  - PR title: `CV-XXXX: <summary>`.
  - Update the card: `Branch` and `Status: In progress` when starting; `PR` and `Status: In review` when the PR opens.
- **PR bodies** use the `mattpocock-skills:pr` template: Summary, Evidence, Merge Danger.
- **Notion templates** for `intent.md` and `spec.md` are in Compendium / Notes.
