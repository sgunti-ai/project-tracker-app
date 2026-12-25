# M365 Migration Command Center: Main UI Upgrade

This is a GitHub/Vercel-ready static frontend for the existing Supabase project `galzoqsmyipaaihukwts`.

## New main navigation
- Executive Dashboard
- **Master Activities**: + Add Tasks, Filters, editable planned finish, Assign To (name only), status and completion
- **Workload Schedules**: editable planned start and finish dates
- **Milestones**: dedicated main tab
- My Tasks, Gantt, Migration Waves, RAID Heat Map, Admin & Import

## Deployment
1. Back up the current GitHub repository before replacing files.
2. Replace root `index.html` and `app.js` with these files.
3. **Keep the existing working `config.js`** with your Supabase publishable key. The supplied `config.js` is a placeholder only.
4. Commit to the branch connected to Vercel and wait for deployment.
5. Sign in and verify all three main tabs and an ad hoc task insertion.

## Database prerequisites
- `project_records` exists with `kind`, `record_id`, `data` (JSONB), `status`, `progress`.
- The previous `assign_master_activity` RPC and approved-member profile policy exist.
- Supabase RLS must allow approved members to update `data` and `status`/`progress` and **insert** master activities. The original starter schema's `admin can seed records` INSERT policy permits only admins to add tasks. To let approved members add tasks, apply the optional SQL below with appropriate project authorization:

  CREATE POLICY "approved members can add tasks" ON public.project_records FOR INSERT TO authenticated WITH CHECK (public.is_approved() AND kind = 'master_activities');

  This broadens INSERT only for approved accounts and only for master activities. It does not grant anonymous access.
- Date changes update JSONB values in `data` using the existing UPDATE policy.

## Data behavior
- Existing 295 records are preserved. Do not re-import `seed.json`.
- New tasks receive unique IDs of the form `ADHOC-<UUID>`.
- Assigned members appear by display name only, not email, in the Master Activities dropdown.
- All approved members may edit task status and progress regardless of assignee.
- Filters appear from the **Filters** button, next to **+ Add Tasks**.
- Supabase Realtime refreshes connected clients after record changes when configured.

## Security and testing
- Keep the repo private for internal project use, even if it currently is public.
- Never commit the seed file, workbook inventory, password, or Supabase secret/service_role key.
- Email ownership is not verified in the requested login flow. Independently verify team members before approval.
- Test admin and approved-member task creation, date editing, pending-member denial, and cross-browser updates.

The package has not been pushed to GitHub or deployed to Vercel by Copilot.
