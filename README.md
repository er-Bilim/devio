<div align="center">

# devio 🚇

**Interactive roadmaps for getting into IT**

Every direction is a metro line: stations in the right order,
progress on the map, and a streak that keeps you on track.

<br>

`FastAPI` · `SQLAlchemy 2.0 async` · `PostgreSQL 17` · `Alembic`

`Next.js 16 App Router` · `TypeScript` · `Tailwind` · `TanStack Query` · `Zustand`

</div>

<br>

---

<br>

> **🚧 Redesign in progress.** The metro stays – the mood changes.
> Screens are moving to the new style one by one, so some pages
> still look the old way. More in the [Redesign](#redesign) section.

<br>

## 🚀 Quick start

All you need is Docker.

```bash
git clone https://github.com/er-Bilim/devio.git && cd devio
cp backend/.env.example backend/.env    # set SECRET_KEY
docker compose up --build
```

A minute later everything is up:

| | |
|---|---|
| **Frontend** | http://localhost:3000 |
| **API + Swagger** | http://localhost:8000/docs |
| **PostgreSQL** | localhost:5432 – database `devio`, the test database `devio_test` is created automatically |

Migrations run on startup. Ports are bound to `127.0.0.1`.

<br>

## ▶️ Run modes

```bash
docker compose up                         # dev – bind mounts, hot reload
docker compose -f docker-compose.yml up   # production rehearsal – code baked into the image
./dev.sh                                  # database and backend in Docker, frontend on the host
```

<br>

## 🧪 Tests

```bash
cd backend && pytest -v
```

Integration tests against a real Postgres: the full auth cycle
(register → login → refresh rotation → revoke → logout), idempotent
stage completion, and streaks across parametrized date scenarios.

Isolation via savepoint transactions: every test starts with a clean database.
CI runs tests, lint and the frontend build on every PR – red doesn't get merged.

<br>

## 🗂️ How the code is organized

```
backend/app/
├── routers/      HTTP layer: take the request → return the response, no SQL or logic
├── services/     use cases: transactions, multi-step operations
├── queries/      all of the project's SQL
├── models/       tables grouped by domain
├── schemas/      Pydantic contracts
└── tests/        fixture ladder client → registered → auth

frontend/src/
├── app/          Next routes: pages only assemble widgets
├── widgets/      page sections
├── features/     user actions
├── entities/     domain entities: data and how it's displayed
└── shared/       API client, UI kit, generated types
```

Frontend types are generated from the backend's OpenAPI schema with `npm run gen:api` –
one contract, never duplicated by hand.

<br>

## 💡 Decisions I'm happy with

**Auth.** JWT in httpOnly cookies: a short-lived access token and a rotating refresh token.
Refresh tokens are stored as hashes – a stolen token that has already been used is worthless.
Passwords are hashed with argon2.

**Static instead of requests.** Public pages – roadmaps, directions,
the about page – are rendered at build time and served ready-made. The backend
stays asleep until the content changes: tag-based invalidation through a protected endpoint.

**Two transports.** Server-side requests are split by kind of data: public data
goes without cookies and is cached, personal data goes with cookies and no cache.
A single cookie read in a shared parent makes the whole tree dynamic, so auth
is initialized on the client.

**Streaks in SQL.** Consecutive days are counted in a single query with window functions,
not in a Python loop.

**Filters in the URL.** The badge filter lives in the URL and changes through
`history.replaceState` – you can share a link, and switching filters
doesn't hit the server.

<br>

<a id="redesign"></a>

## 🎨 Redesign

The first version was neon. But someone who has just decided to get into IT
needs a calm road, not a nightclub sign. So the visual language is moving
to something softer: the same metro map, just quieter and warmer.

**What stays.** The metro is the core metaphor. A direction is a line, a stage is
a station, progress is the filled-in track, the current stage is "you are here".
The train is still waiting at the first station.

**What changes.**

| | before | now |
|---|---|---|
| mood | neon, glows, hard shadows | soft dark red, no glows |
| theme | light and dark | dark only |
| avatar | uploaded image | a pixel animal picked from your username – yours, for good |
| badge rarity | card size | material: a shimmering frame for legendary, a night sky for mythic |
| fonts | – | Unbounded, Onest, Nunito, JetBrains Mono, no italics |

**Palette.**

| token | color | used for |
|---|---|---|
| background | `#141011` | warm near-black with a hint of wine |
| coral | `#E08A7E` | main accent, the Frontend line |
| dusk | `#98A7C6` | the Backend line |
| sand | `#E2B886` | streaks and rewards |
| sage | `#9DBBA3` | "completed" |

Screens are moving over one at a time: home, directions, how it works,
badges, profile, user menu, sign in and sign up.

<br>

## 🤖 Automation

CodeRabbit – PR descriptions and automated review. Qodo – a second opinion.
pr-size-labeler – change size. Ruff locally and in CI.

<br>

## 📍 Status

**Done** ✅ – auth, roadmaps, progress, streaks, statistics, profiles,
badges with five rarity tiers and filters, tests, CI, one-command Docker,
caching for public pages.

**In progress** 🔧 – the soft metro redesign, content.

**Next** 🗺️ – deployment, i18n.

<br>

---

<div align="center">

*built at night, running around the clock* 🌙

</div>