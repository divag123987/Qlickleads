# Qlickleads

A lead-generation workspace for Clients, GTM Engineers, and SDRs — with an
Admin console for managing clients, user assignments, and analytics. Full
client/server app: Node/Express + SQLite API, React (Vite) frontend.

## What's inside

```
quickleads/
  backend/     Express API + SQLite database (JWT auth, pagination, bulk import)
  frontend/    React app (Vite) that talks to the API
```

## 1. Run the backend

```bash
cd backend
npm install
cp .env.example .env      # edit JWT_SECRET and default admin credentials
npm start                 # http://localhost:4000
```

On first boot it creates `quickleads.db` (SQLite file) and seeds one
**super admin** account using `DEFAULT_ADMIN_USERNAME` / `DEFAULT_ADMIN_PASSWORD`
from `.env` (defaults to `divyansh@jobqlick.com` / `DShree@123`). Login
accepts either a username or an email — whatever you put in that field.
**If you already ran this app before this update**, your database already
has an old default admin seeded and this won't overwrite it; either drop
`quickleads.db` for a clean start, or update that user's row directly
(`UPDATE users SET username='divyansh@jobqlick.com', password_hash=... WHERE role='admin'`
with a bcrypt hash) — there's no "reset admin password" UI yet.

## 2. Run the frontend

```bash
cd frontend
npm install
npm run dev                # http://localhost:5173
```

If your API isn't on `http://localhost:4000/api`, create `frontend/.env`:

```
VITE_API_URL=https://your-api-host.com/api
```

## Profile photos & editing

Every logged-in user (Client, GTM Engineer, SDR — Admin too) can click
their own name/avatar in the top bar to open a profile card: change photo,
name, and password. Photos are resized to a small square thumbnail in the
browser before upload, so nothing heavy ever hits the server. This only
ever edits `req.user`'s own row server-side — there's no way to reach
another account through this endpoint.

## Client photos

When an admin adds or edits a client, they can upload a photo the same
way — it shows next to the client's name in the admin client list and in
the top bar for anyone working that client.

## Analytics

The Admin console has an **Analytics** tab: per-client totals for
LinkedIn and Email leads, a status breakdown bar for each, priority-lead
counts, and leads added in the last 7 days. It's built from four `GROUP BY`
queries total (not once per client), so it stays fast regardless of how
many clients or leads exist.

## Priority leads

Any Client, GTM Engineer, or SDR with access to a given client can star a
lead on the LinkedIn or Email tab. Starred leads show up in that client's
shared **Priority** tab — combined across both LinkedIn and Email, newest
save first, with who saved it (`Saved by`) and when. It's shared state per
client, not per user: whoever stars it, everyone with access to that
client sees it there, same as the LinkedIn and Email tabs.

Under the hood this is two columns (`is_priority`, `priority_by`,
`priority_at`) on the existing lead tables plus one combined `UNION ALL`
query (`GET /api/leads/priority`) that joins in the saver's name — no
separate priority table, no per-row lookups.

## How access control works

- **Admin** logs in, creates **Clients**, then creates **Client / GTM
  Engineer / SDR** user accounts and assigns them to one or more clients.
- **Client** users are tied to exactly one client and always land on that
  client's workspace.
- **GTM Engineer** and **SDR** users can be assigned to multiple clients and
  get a dropdown in the top bar to switch between them.
- Every lead read/write is checked server-side (`assertClientAccess` in
  `middleware/auth.js`) against the requesting user's actual assignments —
  not just hidden in the UI — so a user can't fetch another client's leads
  by guessing an ID.

## Performance notes (what changed for scale)

- **Pagination, not "load everything."** `GET /api/leads/:type` takes
  `page` / `pageSize` / `search` and returns a page of rows plus a total
  count — two indexed queries, regardless of how many leads a client has.
- **Indexes match the access pattern.** `(client_id, created_at DESC)` on
  both lead tables means "this client's leads, newest first" is an index
  range scan, not a table scan + sort.
- **Newest-first everywhere.** Every list and every fresh insert is ordered
  by `created_at DESC`, so a lead you just added or imported is always on
  page 1.
- **No N+1 queries.** The admin user list uses one `LEFT JOIN` +
  `GROUP_CONCAT` query to get every user's assigned client names, instead
  of looping per-user. Bulk CSV import runs as a single SQLite transaction
  with one prepared statement reused per row, instead of one round trip
  per lead.

## Deploying

Any host that runs Node works (Railway, Render, Fly.io, a small VPS, etc.).
Two practical options:

1. **Split deploy** — backend as a Node service (with a persistent disk for
   `quickleads.db`), frontend as a static build (`npm run build` in
   `frontend/`, serve the `dist/` folder from Netlify/Vercel/any static
   host), pointed at the backend via `VITE_API_URL`.
2. **Single box** — run the backend with a process manager (pm2/systemd)
   and serve the frontend's `dist/` folder with the same Express app or
   nginx in front of both.

For anything beyond a handful of concurrent users, swap SQLite for
Postgres by replacing `db.js` — the query shapes (indexed, paginated,
batched) carry over directly.
