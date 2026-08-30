# Trading Education Platform

A single-page marketing site for a trading-education service — twelve hand-built
React sections, no UI framework, no component library.

**Stack:** React 19 · Vite · plain CSS · Express (small stats endpoint)

> **Scope note.** This is a front-end project. The `server/` directory holds a
> ~40-line Express service exposing one `/api/stats` endpoint that returns
> hard-coded marketing figures; it opens a PostgreSQL pool but does not currently
> read from it, and `schema.sql` describes tables the app does not yet use. For
> backend work, see
> [PropTrade Tracker](https://github.com/toutoumerch-lab/proptrade-tracker) or
> [TradeOS](https://github.com/toutoumerch-lab/tradeos).

---

## What it demonstrates

The interesting part is the CSS. Every section is styled by hand — no Tailwind,
no shadcn, no Bootstrap — which means the layout, responsive behaviour, animation
and visual rhythm are all written rather than composed from a kit.

- **One component + one stylesheet per section.** `Hero.jsx` / `Hero.css`,
  `Pricing.jsx` / `Pricing.css`, and so on, so a section can be changed or removed
  without touching anything else.
- **Twelve sections:** hero, how it works, course experience, live trading,
  trading chart, dashboard preview, philosophy, founder, pricing, community,
  trust, footer CTA.
- **No runtime dependencies beyond React.** `package.json` lists exactly `react`
  and `react-dom`.

## Project structure

```
client/
├── src/
│   ├── App.jsx                 Composes the twelve sections in order
│   ├── components/
│   │   ├── Hero.jsx / .css
│   │   ├── HowItWorks.jsx / .css
│   │   ├── CourseExperience.jsx / .css
│   │   ├── LiveTrading.jsx / .css
│   │   ├── DashboardPreview.jsx / .css
│   │   ├── Philosophy.jsx / .css
│   │   ├── Founder.jsx / .css
│   │   ├── Pricing.jsx / .css
│   │   ├── Community.jsx / .css
│   │   ├── Trust.jsx / .css
│   │   └── FooterCTA.jsx / .css
│   └── assets/
└── vite.config.js

server/
├── index.js                    Express app, one endpoint
├── db.js                       PostgreSQL pool
└── schema.sql                  Table definitions (not yet used by the API)
```

## Getting started

**Prerequisites:** Node 20+.

```bash
git clone https://github.com/toutoumerch-lab/trading-education-platform.git
cd trading-education-platform

# Client
cd client
npm install
npm run dev          # http://localhost:5173
```

The client renders standalone. Run the API only if you want `/api/stats` live:

```bash
cd server
cp .env.example .env
npm install
node index.js        # http://localhost:5000
```

## Environment variables

`server/.env` — see `server/.env.example`.

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | no | `5000` | HTTP port |
| `DB_HOST` | no | `localhost` | PostgreSQL host |
| `DB_PORT` | no | `5432` | PostgreSQL port |
| `DB_NAME` | no | `roberta_trading` | Database name |
| `DB_USER` | no | `postgres` | Database user |
| `DB_PASSWORD` | yes (if the API runs) | — | No default; the pool previously fell back to `postgres` |

## API

| Method | Path | Response |
|---|---|---|
| `GET` | `/api/stats` | `{ tradersTrained, yearsExperience, activeMembers }` — currently constants |

## Scripts

```bash
npm run dev       # Vite dev server
npm run build     # Production bundle to client/dist
npm run preview   # Serve the built bundle
npm run lint      # ESLint
```

## Deployment

`client/dist` is a static bundle — deploy to any static host. The API, if used,
needs a Node 20 runtime and the environment above.

CI runs lint and a production build for the client on every push and pull request.

## Roadmap

Turning the stub into a real backend is the obvious next step:

- Serve `/api/stats` from the database instead of constants
- Add the waitlist / contact capture the CTA sections imply, with validation and
  rate limiting
- Use the `users`, `trades` and `courses` tables `schema.sql` already defines, or
  remove them
- Accessibility pass: focus states, reduced-motion handling, heading order
