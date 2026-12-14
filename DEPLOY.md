# PRANA VENTURE — Deployment Runbook

This project has a React/Vite browser client, Supabase Auth/PostgreSQL, and Supabase Edge Functions for privileged operations. The browser must never receive a service-role/secret key or the operator PIN secret.

> **Deployment target:** Cloudflare Pages for the static Vite frontend and Supabase for the database/auth/Edge Functions. Do not follow older Vercel or client-side PIN-secret instructions in historical notes.

## 1. Security prerequisites

1. Rotate any Supabase service-role key that was ever pasted into a chat, committed or otherwise exposed. Use the current Supabase dashboard and never reuse a leaked credential.
2. Generate a fresh operator secret in a private terminal:
   ```powershell
   node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
   ```
3. Save the value in a password manager. Configure it as the Supabase Edge Function secret named `OPERATOR_SECRET`, and use the identical value only in the private terminal environment for `seed.prod.mjs`.
4. Never define `VITE_OPERATOR_SECRET`. The Vite `VITE_*` prefix makes values browser-visible.

Set the Edge Function secret with the Supabase CLI (replace the project reference with the target project):

```powershell
supabase secrets set OPERATOR_SECRET=<random-secret> --project-ref YOUR_PROJECT_REF
```

The Edge Functions use the Supabase platform-provided secret-key environment for privileged API calls. Do not manually add a service-role/secret key to Cloudflare Pages.

## 2. Create the Supabase project and apply migrations

1. Create or select the target Supabase project.
2. Link the local repository to the project with the Supabase CLI.
3. Review the files in `supabase/migrations/` and apply **all migrations in ascending order**. Do not stop after the initial schema/RLS migrations; later migrations add throttling, column restrictions, Edge Function support and realtime behavior.
4. Confirm RLS is enabled and test the policies with separate operator, supervisor and admin accounts.

Use the Supabase SQL editor or CLI in a controlled test project first. Never run the demo `seed.sql` against a live business database.

## 3. Configure and deploy Edge Functions

Deploy both functions from the repository:

- `operator-login`: accepts a PIN and returns a session only after server-side checks and throttling.
- `admin-users`: verifies the signed-in caller and allows only an active admin to administer users.

Ensure the function CORS allow-list contains the exact Cloudflare Pages production origin. Verify that `OPERATOR_SECRET` is configured as a function secret. The browser sends the user's session token; it never receives the privileged secret.

## 4. Create real company users

1. Copy `supabase/company.config.example.json` to `supabase/company.config.json`.
2. Add real operator names/PINs, manager usernames, machines and components. Keep `company.config.json` out of Git.
3. In PowerShell, set the following for this terminal session only:
   ```powershell
   $env:SUPABASE_URL = "https://YOUR_PROJECT_REF.supabase.co"
   $env:SUPABASE_SERVICE_ROLE_KEY = "<fresh service-role key>"
   $env:OPERATOR_SECRET = "<same value configured for Edge Functions>"
   npm run seed:prod
   ```
4. The production seeder generates unique manager passwords and writes a private `CREDENTIALS.txt`. Give each person only their own credentials, then delete the file securely.
5. Verify one operator PIN login and one manager/admin login against the deployed Edge Functions and RLS policies.

Do not use `npm run seed` or `seed.sql` for production. Those scripts are for disposable demo data and contain known sample identities.

## 5. Deploy the frontend to Cloudflare Pages

Connect this repository to Cloudflare Pages using the Vite preset.

- Build command: `npm ci && npm run build`
- Build output directory: `dist`
- Build environment variables:
  - `VITE_SUPABASE_URL` = the Supabase project URL
  - `VITE_SUPABASE_ANON_KEY` = the anon/publishable key for the client

Only the public anon/publishable key belongs in the frontend. RLS and grants must be correct before exposing real tables. Never configure `OPERATOR_SECRET`, a service-role/secret key, or a database password as a Vite/Cloudflare frontend variable.

## 6. Operational verification

Before sharing the app with employees, test all of the following with non-production test users:

- Operator PIN login, invalid PIN handling, throttling and deactivated-user rejection.
- Manager/admin authentication and role-based page/data access.
- Operator can only create/read their own production entries.
- Manager/admin corrections and deletions create audit records.
- Duplicate operator/component/shift/date rows are rejected.
- Shift 3 entries use the date on which the shift started.
- Month/plan changes, multi-device updates and realtime behavior.
- Backup creation and restore procedure.

Do not put real employee, salary, payroll or production information into the public demo. Record any deployment issues and fix them before using this for real operations.

## 7. Secrets and recovery

- Rotate any service-role/secret credential that has appeared in Git history, chat, logs or screenshots.
- Keep `SUPABASE_SERVICE_ROLE_KEY`, `OPERATOR_SECRET` and manager credentials in a password manager or server-side secrets store.
- Do not paste credentials into ChatGPT, issue comments, README files or commit messages.
- Keep `company.config.json`, `.env` and `CREDENTIALS.txt` out of Git; verify `git status` before every push.
- Maintain regular database backups and periodically test a restore, not just the creation of a backup.
