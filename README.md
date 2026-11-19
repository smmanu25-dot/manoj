# College Campus Connect — Full-stack MVP

A working starter project with React, Express, MongoDB, JWT authentication, student registration, support tickets, and staff status updates.

## Requirements
- Node.js 20+
- MongoDB running locally, or MongoDB Atlas connection string

## Start backend
```bash
cd server
npm install
cp .env.example .env
npm run dev
```
Edit `.env` to set your database connection and a strong random JWT secret. On Windows PowerShell use `Copy-Item .env.example .env`.

## Start frontend (second terminal)
```bash
cd client
npm install
cp .env.example .env
npm run dev
```
On Windows PowerShell use `Copy-Item .env.example .env`.
Open http://localhost:5173

## Free hosted API (Render + MongoDB Atlas)

The existing Express API can be deployed on Render's free web-service tier and use an Atlas free cluster. Free services can sleep when idle, so the first request may take about a minute. This setup is for demos, not production.

1. Create a MongoDB Atlas free cluster and database user. Add the Atlas connection string for `college_campus_connect` as `MONGO_URI` when Render prompts for it. Keep database credentials private.
2. Push this project to a Git provider repository you control; do not include `.env` files.
3. In Render, create a Blueprint from that repository and use `render.yaml`. It creates the API service, generates `JWT_SECRET`, and allows the local frontend origin.
4. After deployment, check `https://<your-api-service>.onrender.com/api/health`.
5. In `client/.env`, set `VITE_API_URL=https://<your-api-service>.onrender.com/api`, then restart the Vite development server.

After deploying the API, add its outbound IP ranges from Render's service **Connect > Outbound** page to the Atlas network access list; avoid allowing all IPs. To seed the hosted database, configure `MONGO_URI` and `SEED_DEMO_PASSWORD` in `server/.env` locally, then follow [DATABASE_SEED_GUIDE.md](./DATABASE_SEED_GUIDE.md). The seed password is shared by newly created demo accounts; existing matching accounts are not reset. Use only throwaway demo data and credentials.

## API routes
- POST `/api/auth/register` (creates student account only)
- POST `/api/auth/login`
- GET `/api/auth/me` (authenticated)
- GET `/api/tickets` (students see their own; staff see all)
- POST `/api/tickets` (authenticated)
- PATCH `/api/tickets/:id/status` (faculty/admin only)
- GET `/api/health`

## Staff accounts
Public registration intentionally creates only student accounts. For local testing, register a user and change their `role` in MongoDB to `faculty` or `admin` using MongoDB Compass. In production, provision staff roles through a secure admin-only workflow.

## Important before production
This is an MVP, not production-ready. Add request schema validation, automated tests, pagination, audit logs, CSRF-aware secure session handling or hardened token strategy, password reset, email verification, permission review, deployment configuration, and monitoring. Session storage is used for simplicity and should be replaced with a more robust authentication approach before real deployment.

## MongoDB Atlas setup (your cluster)
1. In MongoDB Atlas, rotate the database user's password because the previous one was shared in chat.
2. In Atlas Network Access, allow your current IP address (avoid allowing all IPs for production).
3. From `server`, copy `.env.example` to `.env` and replace `<YOUR_NEW_PASSWORD>` with your new password. URL-encode reserved characters in the password (`@`, `:`, `/`, `#`, `%`, `?`, etc.).
4. Replace `<GENERATE_A_LONG_RANDOM_SECRET>` with a cryptographically random secret (e.g. `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`).
5. Run `npm install` and `npm run dev` inside `server`. The app connects to `college_campus_connect` and MongoDB creates collections on first document insert.
6. Check http://localhost:5000/api/health (this only works after MongoDB connects).

Never put the MongoDB URI in `client/.env`, browser code, or GitHub.

## Database-backed campus modules (premium update)

After configuring `server/.env` and starting MongoDB, the frontend now loads announcements, events, departments, and notifications through `/api/campus/*` endpoints. Faculty and admins can publish announcements and events; students can register for upcoming events; all signed-in users can submit feedback. These modules use existing Mongoose collections and the sample seed script. Run `npm run seed` with `CONFIRM_SEED=YES` in the server folder to add demonstration data. No live Atlas data was changed by preparing this ZIP. Only run the seed script on a development database; it inserts demonstration records.
