# Sandwitchy / طلباتي

An Arabic-language (RTL) **group food-ordering** web app. One person opens an ordering session and shares the link; everyone adds their items, and when the admin closes the session the totals — with the delivery fee split between participants — are pushed to a Telegram bot through an n8n workflow.

## How it works

1. An admin opens a session and shares its link with the group.
2. Participants add their food items to the shared order.
3. The admin closes the session; totals and the per-person delivery split are calculated.
4. The completed order is sent to the `N8N_WEBHOOK`, and n8n forwards it to Telegram (optionally logging it to Google Sheets — see `TELEGRAM_SETUP.md` and `n8n-workflow.json`).

## Features

- Group ordering sessions with expected members, favorites, promo codes, and order history.
- User accounts with saved addresses, plus a separate admin login (admin UI via `?admin=1`).
- Order status tracking and notifications.
- Restaurant opening-hours settings.
- Single-file Express backend (`server.js`) with SQLite storage (`better-sqlite3`); on Vercel it falls back to in-memory storage.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Lucide icons |
| Backend | Node.js, Express 4 |
| Database | SQLite (`better-sqlite3`), in-memory fallback on Vercel |
| Automation | n8n webhook -> Telegram bot |
| Deployment | Vercel (`vercel.json`) |

## Getting started

```bash
git clone https://github.com/mohamedelfert/sandwitchy.git
cd sandwitchy
npm install
```

Run the server (API + built frontend) on port 3000:

```bash
npx vite build
npm run dev
```

For frontend development with hot reload, run both in separate terminals:

```bash
npm run dev      # API server on :3000
npm run client   # Vite dev server on :5173, proxies /api to :3000
```

Or use the one-shot script: `./start.sh` (install + build + serve).

## Environment variables

None are required for the server to boot, but these change behavior:

| Variable | Purpose |
|---|---|
| `PORT` | Server port (default `3000`) |
| `N8N_WEBHOOK` | POST target for completed orders (Telegram via n8n) |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | Admin credentials (change the defaults!) |
| `ADMIN_SESSION_SECRET` / `JWT_SECRET` | HMAC secrets — set for persistent deployments |
| `DB_PATH` | Overrides the default `data/sandwitchy.db` |

See `TELEGRAM_SETUP.md` for the full n8n + Telegram + Vercel wiring.
