# PRANA VENTURE — CNC Production Tracking

A production-tracking application for CNC manufacturing teams. Operators record output by shift; supervisors and administrators manage plans, capacity and operational data through a Plan vs Actual dashboard.

> **Project status:** portfolio project / working prototype. The repository contains a local demo data layer and a Supabase-backed deployment path. A successful local build is not proof of a configured production deployment; verify the Supabase project, migrations, Edge Functions and access policies before using company data.

[![CI](https://github.com/Akilanan/prana-production-app/actions/workflows/ci.yml/badge.svg)](https://github.com/Akilanan/prana-production-app/actions/workflows/ci.yml)

## Core workflows

- Shift-based production entry (06:00–14:00, 14:00–22:00 and 22:00–06:00).
- Plan vs Actual production reporting by component, machine and month.
- Machine loading / capacity planning and operation routing.
- Role-specific operator, supervisor and administrator experiences.
- Duplicate-entry constraints, audit events and Supabase Row-Level Security.
- Real-time dashboard updates when the required migrations and realtime configuration are applied.

## Architecture at a glance

\`\`\`mermaid
flowchart TB
  Operator[Operator workflow] --> App[React application]
  Manager[Supervisor / admin workflows] --> App
  App --> Selector[Data-layer selector]
  Selector --> Local[Local browser-storage demo]
  Selector --> Supabase[Supabase-backed mode]
  Supabase --> DB[(PostgreSQL)]
  Supabase --> Functions[Supabase Edge Functions]
  DB --> Policies[Row-Level Security and audit triggers]
\`\`\`

The local demo and hosted data path are separate modes. The diagram describes the intended Supabase-backed architecture; it does not imply that a production Supabase project is configured.


## Stack

React 18 · Vite 5 · Tailwind CSS · Supabase Auth · PostgreSQL · Supabase Edge Functions · Recharts · Docker (optional local database tooling).

## Run the local demo

Requires Node.js 20+ and npm.

```bash
npm ci
npm run dev
```

The local demo uses browser storage; it is not a shared multi-user database. Its sample PINs and sample manager credentials are intentionally disposable **local-demo-only credentials**. Never use them for a live shop floor or a real Supabase project.

## Supabase-backed mode

The browser uses only the Supabase project URL and anon/publishable key:

```env
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR-ANON-OR-PUBLISHABLE-KEY
```

These values are public browser configuration. Database security must come from correctly configured RLS policies and least-privilege grants. **Never put a Supabase service-role/secret key in a Vite variable, frontend bundle, theme setting or public repository.**

### Operator authentication boundary

The production operator PIN flow calls the `operator-login` Supabase Edge Function. The function holds `OPERATOR_SECRET` server-side and performs the PIN-to-authentication exchange with server-side throttling.

- Set `OPERATOR_SECRET` in **Supabase Edge Function secrets**.
- The production seeding command must use the same value in its private terminal environment.
- Do not create `VITE_OPERATOR_SECRET`; do not put the secret in Cloudflare Pages build variables.
- `admin-users` is also a Supabase Edge Function. It validates the caller's authenticated session and admin role before using the platform-provided secret key.
- The old client-side PIN-secret mechanism is retired.

For production user setup, follow [DEPLOY.md](DEPLOY.md) and use `npm run seed:prod` with a private `company.config.json`. The production seed generates unique manager passwords and does not create fake production entries. Its credential sheet is private and must be deleted after credentials are distributed.

The regular `seed.mjs` and `seed.sql` are disposable demo/test seeders only. They contain known sample identities and require explicit opt-in; never use them for a real business rollout.

## Build and verify

```bash
npm ci
npm run build
npm run check-dist
```

GitHub Actions runs these checks on pushes and pull requests. The pre-deploy check confirms the build contains the expected Supabase project configuration.

## Data integrity and security model

- RLS policies separate operator-owned production entries from manager/admin views.
- Database constraints prevent duplicate operator/component/shift/day entries.
- Trigger-based audit records capture corrections/deletions.
- The Edge Function keeps the operator PIN secret out of the browser.
- The service-role credential bypasses RLS; it belongs only in a secure terminal or server-side secret manager.
- Do not use real employee, payroll or production data in the public demo.

## Repository layout

```
src/
  App.jsx                 # operator, manager, planning and reporting UI
  lib/
    db.js                 # local demo vs Supabase data-layer selector
    localDb.js            # local-only demo storage
    supabaseClient.js     # public Supabase client + Edge Function calls
supabase/
  migrations/             # schema, RLS, throttling, audit and realtime changes
  functions/
    operator-login/       # server-side PIN authentication
    admin-users/          # privileged user administration
  seed.prod.mjs           # real company setup; generates manager passwords
  seed.mjs                # disposable demo seeding only
  seed.sql                # disposable SQL demo seeding only
scripts/
  check-dist.mjs          # fail build if expected Supabase config is absent
```

## Before a real deployment

1. Rotate any service-role key that was ever shared or committed.
2. Apply and verify every migration in `supabase/migrations/` in ascending order.
3. Set `OPERATOR_SECRET` as a Supabase Edge Function secret.
4. Set only the Supabase URL and anon/publishable key in Cloudflare Pages.
5. Seed real accounts with `seed.prod.mjs`; do not run demo seeds.
6. Test operator login, manager login, role boundaries, RLS, shift-3 date handling, duplicate prevention and audit logging using test accounts.
7. Confirm backups and recovery procedures before storing real operational data.

See [DEPLOY.md](DEPLOY.md) for the deployment runbook.
