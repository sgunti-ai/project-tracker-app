# Migration Command Center · UI v2

A GitHub/Vercel-ready static frontend for the existing Supabase project `galzoqsmyipaaihukwts`.

## What changed
- Redesigned sign-in and registration pages with responsive split-screen layout.
- Registration adds **full name, designation, department and optional contact number**. These fields are passed as Supabase Auth user metadata. Existing `profiles` schema still stores display name and email; designation, department and phone are available in `auth.users.raw_user_meta_data` and are not automatically copied to `profiles`.
- **All Records restored**, with a dropdown covering all 13 original collections. Master Activities, Workload Schedules and Milestones also have their own main navigation items.
- Master Activities filters: **Phase, Priority, Status**, combinable, with record count and reset.
- Executive Dashboard contains enhanced **interactive Gantt**, **clickable RAID heat map** with filtered risk list, and **migration wave cards**. Separate Gantt, RAID and Waves tabs are intentionally removed.
- Existing editable dates, task creation, assignment, My Tasks, user approval, and realtime refresh preserved.

## Deployment to GitHub and Vercel
1. Back up your existing repo.
2. Replace `index.html` and `app.js` and add `styles.css` in the repository root.
3. **Keep your existing working `config.js`** with your public Supabase publishable key. The supplied config is only a placeholder.
4. Commit to the production branch connected to Vercel.
5. Sign in and verify the 295 existing records load. No seed re-import is needed.

## Supabase prerequisites
- Existing `project_records` and `profiles` tables with RLS.
- Existing `assign_master_activity` RPC and approved-member SELECT policy for member dropdowns.
- To let all approved members add ad hoc tasks (rather than only admins), apply the optional policy below once in Supabase SQL Editor, after reviewing permissions:

  CREATE POLICY "approved members can add tasks" ON public.project_records FOR INSERT TO authenticated WITH CHECK (public.is_approved() AND kind='master_activities');

- Approved members must have UPDATE privileges for the `data`, `status` and `progress` fields.

## Security
- No email verification or OTP per your requested workflow. Admins should independently verify identities before approving registration.
- `config.js` may contain only the public publishable key, never the secret/service_role key.
- Never commit `seed.json`, Excel inventory files or credentials. A private repository is recommended for an internal project.
- The project data remains in Supabase and is fetched after authentication.

## Verification checklist
- Register a test user with designation and department, then approve as Super Admin.
- Check All Records dropdown lists all original modules.
- Filter Master Activities by phase + priority + status simultaneously.
- Click a RAID heat-map cell and verify only matching risks appear, then clear.
- Click a Gantt phase to open filtered Master Activities.
- Change a workload date and verify a second browser session receives the update.
- Confirm task assignment and My Tasks still work.

The package is built and JavaScript syntax-checked, but **not deployed to GitHub/Vercel** and not tested against your live Supabase credentials.
