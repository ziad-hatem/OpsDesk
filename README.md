# OpsDesk

[![CI](https://github.com/ziad-hatem/OpsDesk/actions/workflows/ci.yml/badge.svg)](https://github.com/ziad-hatem/OpsDesk/actions/workflows/ci.yml)

A multi-tenant support console: tickets, orders, customers, incidents, SLA rules, automation and reporting in one Next.js app on Supabase.

**[Live app](https://ops-desk.ziadhatem.dev)** · **[Case study](https://ziadhatem.dev)** · [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Decisions](docs/DECISIONS.md)

Built solo as a personal project. All data in the demo is made up.

![OpsDesk dashboard](opsdesk/screenshots/02-dashboard-desktop-1440.png)

| Tickets | Ticket detail |
|---|---|
| ![Tickets list](opsdesk/screenshots/04-tickets-list-desktop-1440.png) | ![Ticket detail](opsdesk/screenshots/05-tickets-detail-desktop-1440.png) |

## What it does

- **Tickets:** status and priority lifecycle, internal notes, mentions, attachments, tags and SLA due dates.
- **Orders:** line items, a full status history and Stripe Checkout payment links sent by email.
- **Customers:** one timeline per customer, plus a separate passwordless portal where they reply to tickets and pay orders.
- **Incidents:** an internal view and a public status page that only shows what is marked public.
- **SLA engine:** first-response and resolution targets per priority, with warnings, breaches and automatic reassignment.
- **Automation:** trigger, condition and action rules across tickets, orders, customers and incidents.
- **Access control:** four system roles, custom roles with permission overrides, and optional approval requests for risky actions.
- **Audit log:** who did what, across the whole workspace.
- **Sign-in:** password, Google, magic link and passkeys, with optional email-code MFA.
- **Reports:** response and resolution times, SLA compliance, backlog, CSV export and scheduled emails.

Every record belongs to an organization, and one user can belong to several.

## How it is built

```mermaid
flowchart LR
    Staff["Staff console"] --> App
    Portal["Customer portal"] --> App
    Status["Public status page"] --> App
    App["Next.js route handlers<br/>RBAC, SLA and automation engines"] --> DB[("Supabase Postgres")]
    App --> Auth["Supabase Auth via NextAuth"]
    App --> Stripe
    App --> Resend["Resend email"]
    App --> Blob["Vercel Blob files"]
    Stripe -. webhook .-> App
```

| Area | Tools |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| Data and identity | Supabase Postgres, Supabase Auth, NextAuth v5, `next-passkey-webauthn` |
| Interface | Tailwind CSS 4, Radix UI, TanStack Table, Recharts, React Hook Form, Redux Toolkit |
| Services | Stripe, Resend, Vercel Blob |
| Tests | Vitest, Testing Library, Playwright |

## Run it locally

You need a Supabase project and a Resend account. Stripe is only needed for payments.

```bash
npm install
npm run dev
```

Create `.env.local` first with at least these values. The full list is in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase client key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase key |
| `NEXTAUTH_SECRET` | Session signing secret |
| `NEXTAUTH_URL` | App base URL |
| `RESEND_API_KEY` | Transactional email |

Then apply the SQL files in `db/` in the order given in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Tests

```bash
npm test            # 61 unit and component tests
npm run test:e2e    # 12 Playwright tests, Chromium
```

GitHub Actions runs the unit and component tests and a production build on every push and pull request. Lint runs too, but it only reports for now because some errors are still open. The Playwright tests run locally.

Coverage is concentrated on the sign-in flows, state slices and validation helpers. The API routes and engines are not covered yet.

## Known limits

- Row Level Security covers the three auth tables that belong to a single user. Every other table is isolated by `organization_id` checks in the server code.
- Schema changes are plain SQL files applied by hand. There is no migration tool yet.
- Scheduled reports need an external cron call.
- Live notifications poll the server every five seconds.

More detail is in [docs/SECURITY.md](docs/SECURITY.md) and [docs/TESTING.md](docs/TESTING.md).

## License

No license file yet, so default copyright applies.
