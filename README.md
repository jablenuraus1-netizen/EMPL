# Horalo — Time Tracking & Workforce Dashboard

A full-stack reconstruction of the **Horalo** studio time-tracking and workforce dashboard built with:

- **Frontend:** Vanilla HTML, CSS, and ES Modules (zero frontend frameworks, zero external fonts, zero external image URLs, original inline SVG icons & charts).
- **Backend:** Node.js 22.5+ / Node.js 24 compatible **Express 4** server using built-in `node:sqlite` (`DatabaseSync`).
- **Database:** Normalized SQLite schema with WAL mode, foreign keys, `runTransaction` helper, idempotent seeding (`--reset` supported), and date-anchored demo data.
- **Security:** `bcryptjs` password hashing, SQLite-backed sessions with rotation on authentication, `crypto.timingSafeEqual` CSRF protection on all mutating routes (including login/register/logout), CSV formula-injection neutralization, strict CSP & security headers, and rate limiting.

## Quick Start (Full-Stack Mode — Node.js 22.5+ / 24)

```bash
cp .env.example .env
npm install
npm run seed        # Optional: server auto-seeds on first run
npm start           # http://127.0.0.1:3000
```

Demo account seeded by default:
- Email: `tomas@fernhill.studio`
- Password: value of `SEED_DEMO_PASSWORD` (default `HoraloDemo2026!`)

Reset demo data via CLI:
```bash
npm run seed:reset
```

## Static Demo Mode (GitHub Pages)

The `build:pages` script outputs a static, client-side demonstration bundle into `dist-pages/`. In static demo mode, there is **no Express backend, no SQLite database, and no server-side authentication** — all state changes persist only in `localStorage` and a clear demo banner is displayed.

```bash
npm run build:pages
```

## Scripts

- `npm start` — Run the Express + `node:sqlite` server.
- `npm run dev` — Run with Node watch mode.
- `npm run seed` / `npm run seed:reset` — Seed or reset the SQLite database.
- `npm run build:pages` — Build the static GitHub Pages bundle (`dist-pages/`).
- `npm run check` — Syntax-check all JS files (`node --check`) and verify local asset paths.
- `npm test` — Run Node unit & integration tests (`node --test`).
- `npm run test:e2e` — Run Playwright E2E suite (requires `npm install` + `npx playwright install chromium`).

## Included Pages (10 Primary / 28 Secondary Views)

1. **Dashboard** — KPIs, morphed Tracked Hours chart (`Hours` / `Projects` / `Employees`), live timer card, Productivity donut, Team activity, Attendance bars, Project distribution, Leave requests, Recent time entries, Upcoming tasks.
2. **Time Tracking** — Timesheets grid, Live timer, Approvals queue.
3. **Attendance** — Today check-in board & timeline, Month view, Shifts.
4. **Employees** — Directory (grid/list), Teams, Org chart.
5. **Projects** — All projects, Budgets, Clients.
6. **Tasks** — Kanban Board, List view.
7. **Office Management** — Interactive Desk floor plan, Rooms, Equipment.
8. **Leave & Holidays** — Requests queue, Calendar, Holidays.
9. **Reports** — Hours, Productivity, Export (CSV/JSON).
10. **Settings** — Profile, Workspace, Notifications, Appearance (Light/Dark), Data (Reset demo / Export).

## Reports & Documentation

Inspection, audit, security, build, deployment, and readiness reports live in `reports/`.

## License

MIT — see `LICENSE`.
