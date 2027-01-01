# hijack-code
# roomly now — MVP 01

A responsive interior discovery experience built with Next.js App Router, TypeScript, Tailwind CSS v4 and Supabase.

## Requirements
- Node.js 20.9 or newer
- npm
- A Supabase project (optional for the demo; required for live database content)

## Run locally

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000. On Windows PowerShell, copy the environment file with:

```powershell
Copy-Item .env.example .env.local
```

The homepage works with local starter content even before Supabase is connected.

## Connect Supabase
1. Create a project at https://supabase.com/dashboard.
2. Open **Project Settings → API** (or the project Connect panel) and copy the Project URL and publishable key.
3. Add them to `.env.local` as `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`.
4. In the Supabase dashboard, open **SQL Editor**, paste `supabase/schema.sql`, and run it.
5. Restart the dev server. The discovery feed will use published rows from `public.projects` when rows are available; otherwise it falls back to the local demo content.

## Included interactions
- Responsive desktop/mobile navigation
- Category filters and text search
- Save/unsave project buttons (temporary in-memory state)
- Live project loading from Supabase with local demo fallback

## Current MVP boundaries
Authentication, persistent saved collections, designer onboarding, messaging, enquiries, uploads and admin moderation are not implemented yet. Save state currently resets on refresh. Public project reads are protected by row-level security; add authenticated/admin publishing workflows before accepting user-generated projects.

## Next build milestones
1. Supabase Auth and client/designer account types.
2. Designer profiles and project upload to Supabase Storage.
3. Persistent saves and collections.
4. Designer directory, enquiry forms and messaging.
