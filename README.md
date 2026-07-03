# rod's finance 💰

Rod's finance to-do app — same features as **rod-todos** (tasks, ideas, notes, cloud sync, push reminders), in its own project with separate data storage.

## Features

- To-dos with due dates, categories, drag reorder, daily rituals
- Idea flow with voice transcription
- Journal with daily Bible verse, missed-day backfill, archive by month/year
- Cloud sync across devices (Vercel Blob) — uses `rod-finance-sync.json`, not rod-todos data
- Due-date push reminders (Web Push + daily cron)
- PIN gate — unlock once per device, remembered for 30 days

## Local dev

```bash
npm install
cp .env.example .env.local
# Fill AUTH_TOKEN and blob vars after Vercel setup
npm run dev
```

Runs on the same stack as rod-todos. Use a **separate Vercel project** and **separate Blob store** (or at least different blob filenames — already configured in `lib/site.ts`).

## Deploy

Create a new GitHub repo + Vercel project named `rod-finance`. Set production env vars (same as rod-todos):

- `APP_PIN` — 6-digit login PIN
- `AUTH_TOKEN` — session secret
- `TRUSTED_DEVICE_TOKEN` — optional
- `BLOB_STORE_ID` — Vercel Blob store for this app
- `BLOB_WEBHOOK_PUBLIC_KEY`
- `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY`
- `VAPID_SUBJECT` — optional
- `CRON_SECRET`
- `APP_TIMEZONE` — e.g. `Asia/Singapore`

## Related

- **rod-todos** — general personal to-dos (`c:\Users\sherl\Projects\rod-todos`)
- **rod-finance** — this app, finance-focused copy and isolated sync keys
