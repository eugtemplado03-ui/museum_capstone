# Meridian Museum — QR Exhibit System

A full-stack museum exhibit system. Visitors scan a QR tag next to any exhibit
and instantly see its details on their phone. Staff manage every exhibit —
including uploading photos and generating each exhibit's printable QR tag —
from a password-protected admin dashboard.

## What's inside

- **Node.js / Express backend** with a REST API
- **Real authentication** — bcrypt-hashed passwords, JWT session tokens, rate-limited login
- **Image uploads** — admins attach a real photo per exhibit (stored on disk, served statically)
- **Server-generated QR codes** — each exhibit gets a unique, downloadable/printable PNG tag encoding a link straight to its page
- **Embedded JSON database** (`db/data.json`) — zero setup, no external database server required, fully portable. Swap in Postgres/MySQL later by editing `db/exhibits.js` and `db/users.js` if you outgrow it.
- **Plain HTML/CSS/JS frontend** — no build step, no framework — three pages:
  - `/` — visitor gallery + live camera QR scanner
  - `/exhibit.html?code=EX-001` — the page a scanned tag opens
  - `/admin.html` — curator sign-in + CRUD dashboard

## Quick start

```bash
npm install
cp .env.example .env       # then edit .env — set a real JWT_SECRET
npm run seed                # creates the first admin account + sample exhibits
npm start                   # http://localhost:3000
```

The seed script prints the admin username/password it created (defaults to
`admin` / `museum-admin-2026`, or whatever you set as `SEED_ADMIN_USER` /
`SEED_ADMIN_PASS` in `.env`). **Sign in and rotate this password before
using this in production** — `npm run seed` only creates an account if none
exists yet, so it's safe to leave in the codebase.

## Using it

1. Open `/admin.html`, sign in, and click **+ Add exhibit**. Fill in the
   details and optionally upload a photo.
2. Saving generates a catalog code (`EX-001`, `EX-002`, …) and a QR tag.
   Click **Tag** on any row to preview and download its PNG — print it and
   place it next to the physical exhibit.
3. Visitors open the site on their phone, tap **Open scanner**, and point
   the camera at a tag to jump straight to that exhibit's page. There's
   also a manual code field and a full browsable gallery as a fallback.

## How the QR code finds the right page

Each tag encodes a full URL: `https://<your-domain>/exhibit.html?code=EX-001`.
That means **the QR codes only resolve correctly once this app is running at
a real, publicly reachable URL** (see Deploying below) — while testing on
`localhost` the codes will still work if scanned by a phone that's on the
same network *and* using your machine's LAN IP instead of `localhost`.

## Project structure

```
server.js              Express app entrypoint
db/
  store.js             Low-level JSON file read/write
  exhibits.js           Exhibit queries (list/create/update/delete)
  users.js               User queries
  data.json             The actual data file (created on first run)
middleware/
  auth.js               JWT verification
  upload.js             Multer image-upload config
routes/
  auth.js               POST /api/auth/login, GET /api/auth/me
  exhibits.js            Exhibit REST API + QR generation endpoint
scripts/
  seed.js                Creates first admin user + sample exhibits
public/                 Static frontend (served directly by Express)
  index.html, exhibit.html, admin.html
  css/style.css
  js/api.js, admin.js
uploads/                 Uploaded exhibit photos land here
```

## API reference

| Method | Route                          | Auth | Description |
|--------|--------------------------------|------|-------------|
| POST   | `/api/auth/login`              | —    | `{ username, password }` → `{ token, user }` |
| GET    | `/api/auth/me`                 | ✓    | Returns the decoded token payload |
| GET    | `/api/exhibits`                | —    | List all exhibits |
| GET    | `/api/exhibits/:code`          | —    | Get one exhibit by catalog code (e.g. `EX-001`) |
| GET    | `/api/exhibits/:code/qr`       | —    | Returns a PNG QR tag for that exhibit |
| POST   | `/api/exhibits`                | ✓    | Create an exhibit |
| PUT    | `/api/exhibits/:id`            | ✓    | Update an exhibit (by internal id) |
| DELETE | `/api/exhibits/:id`            | ✓    | Delete an exhibit |
| POST   | `/api/exhibits/upload-image`   | ✓    | Multipart image upload → `{ path }` |

Authenticated routes expect `Authorization: Bearer <token>`.

## Deploying

This is a standard Node/Express app, so it runs on any Node host (Render,
Railway, Fly.io, a VPS, etc.):

1. Set real environment variables (`PORT`, `JWT_SECRET`, and optionally
   `SEED_ADMIN_USER` / `SEED_ADMIN_PASS`) — never commit `.env`.
2. Run `npm install --omit=dev && npm run seed && npm start`.
3. Make sure `db/data.json` and `uploads/` are on **persistent** storage —
   on platforms with ephemeral filesystems (e.g. some serverless/container
   setups), mount a persistent volume for both, or migrate to a real
   database and object storage.
4. Put it behind HTTPS (most hosts do this for you) — QR codes and login
   credentials should never travel over plain HTTP.

## Security notes (read before going live)

- Change `JWT_SECRET` and the seeded admin password — the defaults in this
  repo are for local development only.
- There's a basic in-memory login rate limiter; for production, consider a
  proper rate-limiting layer (e.g. at a reverse proxy) since in-memory
  limits reset on restart and don't share state across multiple instances.
- This system has a single `admin` role. If you need multiple staff
  accounts or permission levels, extend `db/users.js` and the auth routes.
