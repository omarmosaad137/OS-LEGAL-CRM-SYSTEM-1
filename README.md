# OS Legal Web App

A bilingual English/Arabic web app starter for OS Legal.

## Features

- Login screen
- Local demo mode
- Optional Supabase cloud sync
- English/Arabic UI with RTL support
- Leads
- Matters
- Matter detail page
- Tasks
- Document checklist
- Court hearings and important dates
- Admin templates
- Email update queue
- Fee tracking
- PWA install support

## Local setup

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Deploy on Vercel

1. Upload the folder to GitHub.
2. Vercel > Add New Project.
3. Import repository.
4. Framework: Vite.
5. Build command: `npm run build`.
6. Output directory: `dist`.

## Deploy on Netlify

1. Upload the folder to GitHub.
2. Netlify > Add New Site.
3. Build command: `npm run build`.
4. Publish directory: `dist`.

## Enable Supabase cloud sync

1. Create a Supabase project.
2. Open SQL Editor.
3. Run `supabase/schema.sql`.
4. Copy `.env.example` to `.env`.
5. Add:

```text
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

6. Restart dev server.
7. Create a user in Supabase Authentication.
8. Login using that user.
9. Use Settings > Save / Load cloud.

## Important production note

This starter supports local demo mode and simple Supabase snapshot sync.
Before using it with confidential client information, harden the system:

- Staff roles and permissions
- Separate client portal role
- Per-matter access control
- Normalized database tables
- Encrypted document storage
- Audit logs
- Server-side email sending
- Backups
- 2FA
