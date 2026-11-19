# MongoDB Atlas sample data setup

This is a **local, opt-in** seed script; it does not connect to your Atlas cluster until you run it. It uses the `college_campus_connect` database.

## Before running

1. Reset the MongoDB password previously shared in chat.
2. In MongoDB Atlas, ensure the database user has read/write access to the intended database and allow your current IP in Network Access.
3. In `server`, copy `.env.example` to `.env`. Replace the MongoDB password placeholder with your **new** password (URL-encode reserved characters). Set a long random JWT_SECRET and a unique 12+ character SEED_DEMO_PASSWORD. Do not share or commit `.env`.
4. Install Node.js 20+ and run `npm install` inside `server`.

## Run seed

macOS / Linux:

```bash
cd server
CONFIRM_SEED=YES npm run seed
```

Windows PowerShell:

```powershell
cd server
$env:CONFIRM_SEED='YES'
npm run seed
Remove-Item Env:CONFIRM_SEED
```

The script creates collections and indexes for users, tickets, departments, announcements, events, notifications, and feedback. It inserts demo users (`demo.student@example.com`, `demo.faculty@example.com`, `demo.admin@example.com`) using the `SEED_DEMO_PASSWORD` you chose, plus sample records. It does not reset passwords or roles for existing matching accounts. Rerunning avoids duplicate sample records based on identifying fields.

**Security:** These demo accounts are for local development only. Delete or disable them before deploying to a real college environment; do not use this script on a production database. The current website backend only has API routes for auth and tickets; other models are prepared but their API routes and frontend integrations still need to be built.

## Verify

In MongoDB Atlas: Database > Browse Collections > `college_campus_connect`. Confirm the seven collections and their document counts. If the database is not visible, review the terminal error, database user permissions, IP allowlist, and `.env` connection string.
