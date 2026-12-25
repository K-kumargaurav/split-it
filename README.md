# SplitEasy (TypeScript version)

Split expenses with friends, flatmates or travel groups, and settle up over UPI. Built India-first with Next.js 14, TypeScript and PostgreSQL.

SplitEasy keeps the ledger. Money moves directly between people through their own UPI apps, never through this platform.

> The React, Express and MongoDB version lives in [SplitEasy](https://github.com/K-kumargaurav/SplitEasy).

## Features

**Expenses**
- Equal, exact and percentage splits, with support for more than one payer
- Recurring expenses, created by a scheduled job
- Receipt uploads, with OCR that fills in the expense form
- Edits to shared expenses go through proposals that members vote on

**Balances and settlement**
- Direct or simplified debts, chosen per group
- UPI QR codes and copyable UPI IDs for paying from any UPI app
- Two-step settlement: the payer marks it paid, then the receiver confirms

**Groups**
- Email invites and shareable invite links
- Placeholder members for people without an account, plus a guest view
- Full audit log for every group
- CSV and PDF export

**Accounts and notifications**
- Google sign-in, email and password, and one-time codes by email
- In-app and web push notifications
- Installable as a PWA, with an offline page

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router), React 18, TypeScript |
| Styling | Tailwind CSS, Framer Motion |
| Database | PostgreSQL with Prisma 7 |
| Auth | Auth.js (NextAuth v5) |
| Validation | Zod, React Hook Form |
| Client data | SWR |
| Storage | Supabase Storage |
| OCR | Google Cloud Vision |
| Testing | Jest, ts-jest, Testing Library |

## Project structure

```
src/
├── app/          Pages and API routes (REST endpoints under /api/v1)
├── components/   UI components, grouped by feature
├── lib/          Shared helpers: split maths, UPI helpers, validation, auth
└── server/       Business logic: expenses, balances, settlements, audit, export
prisma/           Schema and migrations
tests/            Jest tests, mirroring lib and server
```

## Getting started

You need Node.js 20 or later and a PostgreSQL database.

```bash
git clone https://github.com/K-kumargaurav/split-it.git
cd split-it
npm install

cp .env.example .env      # then fill in your own values
npm run migrate           # apply database migrations
npm run dev               # http://localhost:3000
```

`.env.example` covers the database, auth, Google sign-in, email and avatar storage. Receipt OCR, web push and the scheduled jobs need extra variables of their own.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Generate the Prisma client and build for production |
| `npm test` | Run the test suite |
| `npm run typecheck` | Check types without building |
| `npm run lint` | Run ESLint |

## More

The full product specification is in [SPEC.md](SPEC.md).
