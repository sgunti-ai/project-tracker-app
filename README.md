# M365 Migration Command Center

GitHub/Vercel-ready static application connected to an existing Supabase PostgreSQL database.

## Included
- Executive KPI dashboard, phase progress, workload status
- Interactive Gantt and milestone timeline
- Migration wave cards and RAID heat map
- Master Tracker with **Assign To** dropdown
- **My Tasks** for the signed-in user, with status/progress updates
- Email/password registration, Super Admin approval, real-time data refresh

## Deployment to existing Vercel project
1. Back up your existing GitHub repository before replacing files.
2. Upload `index.html`, `app.js`, `config.js`, `.gitignore`, `README.md` to the **root** of the repository connected to Vercel.
3. In `config.js`, replace `REPLACE_WITH_YOUR_PUBLISHABLE_KEY` with your **existing public Supabase publishable key**. Do not use a secret or service_role key.
4. Vercel framework preset: **Other**, no build command, output directory: root. Push to `main` to redeploy.
5. Sign in using your existing approved Supabase account. The application reads the existing 295 records. **Do not reimport seed.json.**
6. Test assigning a task to a member, opening their My Tasks tab, updating status and observing another session refresh.

## Database prerequisite
The **Assign To** feature depends on the `assign_master_activity` RPC and the approved-members profile SELECT policy from the previous `assignment_migration.sql`. If not already applied, run that migration once in Supabase SQL Editor. My Tasks needs no further schema changes.

## Security
- Keep the repository **private** because it represents an internal project.
- Never commit `seed.json`, Excel inventory files, passwords, access tokens, or Supabase secret/service_role keys.
- `config.js` uses only a public publishable key; Supabase RLS must remain enabled.
- Email addresses are not verified under the requested login flow. Verify team member identity before approval.
- Approved members can edit task statuses and progress, even when another member is assigned.
- The UI is not a substitute for RLS. Test authorization with a pending user and a suspended user.

## Scope
This package contains source code only. It has **not** been deployed to GitHub/Vercel or connected to a live Supabase session by Copilot.
