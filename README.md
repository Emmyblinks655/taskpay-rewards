# TaskPay

TaskPay is a web app where people sign in, complete tasks for a wallet balance, claim free social accounts, spend that balance on phone and utility services, and request payouts. Admins manage the catalog, reviews, and payout queue.

## What it does

Signed-in users can:

- Create an account and sign in with email and password.
- See their balance, how many tasks are active, and how many submissions they have made.
- Open active tasks (follow on X, follow on Instagram, subscribe on YouTube, join Telegram, sign up on a platform, or visit a URL), then submit a username and/or a proof image. Each task can be submitted once and waits for approval.
- Claim an unclaimed free account (platform, username, and password).
- Buy airtime, data, cable TV, electricity, or internet. The purchase is sent to the `process-vtu-order` edge function and charged against the wallet balance.
- View their balance, copy a referral code, and read the latest wallet transactions.
- See people they referred and the commission recorded for each referral.
- Request a payout by bank transfer, cryptocurrency, or mobile money, and review earlier requests. The form requires at least $10.

Admins (a `user_roles` row with role `admin`) can:

- See counts of users, tasks, pending submissions, pending payouts, and free accounts.
- Create and edit tasks, review submissions, and review payout requests.
- Add free accounts and ad records (name, code or image content, and a placement). Ad records are stored from the admin screen; user pages do not render them.
- Manage VTU orders, services, and providers. Saving a new service calls `notify-users`.
- Edit settings for global markup, referral commission, whether KYC is required, and the minimum withdrawal.

## Stack

- Vite, React 18, and TypeScript
- React Router and TanStack Query
- Tailwind CSS, shadcn/ui, and Radix UI
- Supabase Auth, Postgres, Storage (task proof images), and Edge Functions
- Zod for form validation

The browser client is created in `src/integrations/supabase/client.ts`. It reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. `VITE_SUPABASE_PROJECT_ID` is listed in `.env.example` because it was part of the previous env file; the client does not read it.

## Run locally

You need Node.js and npm.

```sh
cp .env.example .env
```

Fill `.env` with the project URL and publishable key from the Supabase dashboard. Do not commit `.env`.

```sh
npm install
npm run dev
```

The dev server listens on port 8080 (`vite.config.ts`).

Other scripts:

```sh
npm run build
npm run lint
npm run preview
```

Removing `.env` from the tree does not erase values already committed. If this repository was public with a real key, rotate that key in the Supabase dashboard. Git history still contains the old file.
