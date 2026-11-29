# CoinVoy

A phone app that shows how much you've spent **today**, **this week** (from Monday) and **this month** (from the 1st), across all your bank and card accounts.

## Screens
| Home | Accounts | No banks yet | Unlock | Sign up |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/ui/main.png" width="160" alt="Home: today, week and month totals per currency, with a reconnect banner"> | <img src="docs/ui/accounts.png" width="160" alt="Account picker with All accounts and per-account checkboxes"> | <img src="docs/ui/empty.png" width="160" alt="Empty state prompting to link a first bank"> | <img src="docs/ui/lock.png" width="160" alt="Face ID unlock screen"> | <img src="docs/ui/signup.png" width="160" alt="Sign-up form with invite code"> |

Rendered from the [Claude Design canvas](https://claude.ai/artifact/FbFtCJtGCYqhgyokiAojh6) (private).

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
- [Original UI](UI.png): the first sketch, predating the spec.
