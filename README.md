# CoinVoy

A phone app that shows how much you've spent **today**, **this week** (from Monday) and **this month** (from the 1st), across all your bank and card accounts.

## What counts as spend
- Purchases, including pending ones, dated by when you made them. A pending purchase is never counted twice once it posts.
- Interac e-Transfers to other people and ATM withdrawals.
- Refunds reduce the total of the period they land in.
- **Not counted:** credit card payments, income, money received, and transfers between your own accounts.

Accounts in different currencies show one total per currency, with no conversion.

## How it works
| Part | Tech |
| :---- | :---- |
| Mobile app (`mobile/`, planned) | React Native (Expo), iOS first |
| Backend (`backend/`) | Express + TypeScript, hosted on Koyeb |
| Database | MongoDB Atlas |
| Bank data | Plaid (Canada and US), read-only |

- Plaid access tokens stay on the backend, encrypted. The phone holds only your login, unlocked with Face ID.
- Transactions are stored and refreshed through Plaid's sync API each time you open the app.

## Status
v1 is a **proof of concept on Plaid Sandbox** (test data). Real bank accounts come after it.

## Docs
- [Intent](docs/intent.md): the problem and the outcome we want.
- [Spec](docs/spec.md): requirements, design and open concerns.
- [Mockups](https://claude.ai/artifact/FbFtCJtGCYqhgyokiAojh6): v1 screens (private).
- [Original UI](UI.png): the first sketch, predating the spec.
