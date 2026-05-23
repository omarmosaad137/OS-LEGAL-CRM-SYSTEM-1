# OS Legal Web App Production Checklist

## Phase 1 — Deployable MVP
- Deploy Vite app on Vercel/Netlify
- Test English/Arabic UI
- Test adding leads, matters, tasks, events and templates
- Test local backup/export

## Phase 2 — Secure backend
- Supabase project
- Authentication
- Snapshot sync
- Regular backups

## Phase 3 — Real firm use
- Replace snapshot storage with normalized tables
- Add roles: Admin, Lawyer, Researcher, Accounts, Client
- Add audit logs
- Add encrypted file storage
- Add matter-level permissions
- Add email sending through backend API

## Phase 4 — Client portal
- Client login
- Client-visible matter updates
- Document upload requests
- Invoice/payment display
- Appointment booking

## Phase 5 — Mobile app
- Use the same web app inside Capacitor
- Add push notifications
- Publish Android/iOS
