<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-light.svg">
  <img src="docs/brand/logo-dark.svg" alt="devio" width="280">
</picture>

🚇 **A metro map into IT**

Every direction is a metro line. Every topic is a station.
Short, plain-language breakdowns, progress on the map, and a streak that keeps you going.

<br>

`FastAPI` · `SQLAlchemy 2.0 async` · `PostgreSQL 17` · `Alembic`

`Next.js 16 App Router` · `TypeScript` · `Tailwind` · `TanStack Query` · `Zustand`


</div>

<br>

> [!WARNING]
> **devio is being rewritten.** The backend and frontend are being rebuilt from scratch around the new design.
> Expect breaking changes, missing pages and unstable APIs until the rewrite lands.
> The stack above is what the project runs on today and may change along the way.

<br>

## 📑 Contents

- [💡 The idea](#-the-idea)
- [🗺️ Pages](#-pages)
- [🎨 Design](#-design)
- [🚀 Quick start](#-quick-start)
- [🗂️ Project layout](#-project-layout)
- [📍 Status](#-status)
- [✍️ Write with us](#-write-with-us)

<br>

## 💡 The idea

Someone who has just decided to get into IT does not need fifty tabs and a list of links.
They need one route, in the right order, and the feeling that they are moving.

| Metro | devio |
|---|---|
| Line | A direction: Frontend, Backend, Mobile, DevOps… |
| Station | One topic: HTML, CSS, JavaScript… |
| Ring line | The Base: Git and English, shared by every direction |
| Transfer | Hop to the Base when a topic is needed |
| "You are here" | Your pixel animal standing on the current station |

Each station is split into chapters of 5–10 minutes. Every chapter has the same shape:
**why it matters → without it / with it → how it works → common mistake → check yourself → dig deeper**.
Answer the question at the end, and the chapter counts toward your streak.

<br>

## 🗺️ Pages

| Page | What's on it |
|---|---|
| Home | The map, departures board, what a station looks like, FAQ |
| All branches | Fan-out metro scheme from the Base, branch catalog with search and filters |
| Branch | Stations as a rail, chapters, transfers, fellow passengers |
| Chapter | Reading column, code with copy, "check yourself", progress sidebar |
| Where to go? | Four questions → a suggested branch with stations and a time estimate |
| How it works | Four steps, streak rules, how a chapter gets written |
| Badges | 40 badges in five rarities, progress toward the closest one |
| Profile | Your animal, branches, streak calendar, badges |
| Sign in / Sign up | Your animal is picked from your username as you type |
| Write with us | Open chapters, AI rules, chapter template, application form |

<br>

## 🎨 Design

The first version was neon. The new one is a night train: dark, warm, calm, with pixel animals from the Tian Shan.

<!-- Screenshots: put them in docs/screens/ -->
<p align="center">
  <img src="docs/screens/index.png" width="49%" alt="Home">
  <img src="docs/screens/roadmaps.png" width="49%" alt="All branches">
</p>
<p align="center">
  <img src="docs/screens/chapter.png" width="49%" alt="Chapter">
  <img src="docs/screens/badges.png" width="49%" alt="Badges">
</p>

### 🧭 Principles

- **Dark only.** One theme, done properly.
- **Plain copy.** No motivational slogans. Every line says what something is or what to do.
- **Pixel only for decoration.** Animals, labels and small accents. Everything you read is in crisp fonts.
- **No decorative circles.** Shapes are squares, octagons and rails, like a metro map.
- **Motion is optional.** Every animation is disabled with `prefers-reduced-motion`.

### 🚪 Logo

<img src="docs/brand/mark.svg" width="56" align="left" alt="">

**Light from a door.** A coral arch with a dark doorway, a blinking terminal prompt `›_` inside, and warm light spilling onto the floor. The way into IT, and the first command you type.

<br clear="left">

### 🔤 Typography

| Font | Role | Weights |
|---|---|---|
| [Geologica](https://fonts.google.com/specimen/Geologica) | Headings, buttons, navigation, UI | 400–800 |
| [PT Sans](https://fonts.google.com/specimen/PT+Sans) | Reading text in chapters and descriptions | 400, 700 |
| [PT Mono](https://fonts.google.com/specimen/PT+Mono) | Code, numbers, counters | 400 |
| [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) | Decoration only: small labels like `ПЕРЕСАДКА` | 500 |

All four have full Cyrillic support.

### 🌙 Palette

**Night**

| Token | Hex | Used for |
|---|---|---|
| `bg` | `#1B1E2E` | Page background |
| `surface-0` | `#15172A` | Footer, code blocks, scheme background |
| `surface-1` | `#252A3F` | Cards |
| `surface-2` | `#2F3550` | Inputs, selected states |
| `line` | `#3A4060` | Borders, empty tracks |
| `text` | `#F3EEE6` | Main text |
| `muted` | `#BEBBCD` | Secondary text |
| `faint` | `#9C99B0` | Hints, captions |
| `ink` | `#1A1110` | Text on bright buttons |

**Accents**

| Token | Hex | Used for |
|---|---|---|
| `coral` | `#FF8466` | Main accent, primary buttons, Frontend line |
| `sun` | `#FFC94D` | Streaks, rewards, registration button, cursor |

**Lines**

| Branch | Hex | Status |
|---|---|---|
| Frontend | `#FF8466` | open |
| Backend | `#73A6FF` | open |
| Mobile | `#5FD08A` | under construction |
| DevOps | `#B193FF` | under construction |
| Data | `#4CCFC3` | planned |
| QA | `#F48BB8` | planned |
| GameDev | `#F0A35E` | planned |
| UI/UX | `#B9DB6E` | planned |

### 🐾 Pixel animals

Eight animals of Kyrgyzstan, 24×24 with shading: **snow leopard, marmot, yak, golden eagle, maral, hedgehog, jerboa, manul**.
Your animal is picked from your username, so it's yours for good. You can change it in settings.

### 🏅 Badges

Badges are octagonal tokens. The rarer the badge, the louder the material:

| Rarity | Look | Holders |
|---|---|---|
| Common | Stone | 35–61% |
| Rare | Blue | 11–27% |
| Epic | Violet | 6–9% |
| Legendary | Gold with glow and rotating rays, wide card | 1–2% |
| Mythic | Holographic diamond, night sky with aurora over the Tian Shan, animated border | 0.1–0.3% |

### 🚇 Metro scheme

All lines leave the Base on the left as one bundle and fan out at 45°.
Stations are ticks, the terminus is a cross-bar.
Lines under construction end at a yellow-black barrier, and planned lines are dashed.

<br>

## 🚀 Quick start

> [!NOTE]
> This describes the current version. During the rewrite these steps may break.

All you need is Docker.

```bash
git clone https://github.com/er-Bilim/devio.git && cd devio
cp backend/.env.example backend/.env    # set SECRET_KEY
docker compose up --build
```

| | |
|---|---|
| **Frontend** | http://localhost:3000 |
| **API + Swagger** | http://localhost:8000/docs |
| **PostgreSQL** | `localhost:5432`, database `devio` (the test database `devio_test` is created automatically) |

Migrations run on startup. Ports are bound to `127.0.0.1`.

```bash
docker compose up                         # dev: bind mounts, hot reload
docker compose -f docker-compose.yml up   # production rehearsal: code baked into the image
./dev.sh                                  # database and backend in Docker, frontend on the host
cd backend && pytest -v                   # tests against a real Postgres
```

<br>

## 🗂️ Project layout

```
backend/app/
├── routers/      HTTP layer only
├── services/     use cases and transactions
├── queries/      all SQL
├── models/       tables by domain
├── schemas/      Pydantic contracts
└── tests/

frontend/src/
├── app/          routes, pages only assemble widgets
├── widgets/      page sections
├── features/     user actions
├── entities/     domain entities
└── shared/       API client, UI kit, generated types
```

Frontend types are generated from the backend's OpenAPI schema with `npm run gen:api`.

<br>

## 📍 Status

| | |
|---|---|
| 🔧 **Now** | Full rewrite around the new design |
| ✅ **Designed** | Home, all branches, branch, chapter, where to go, how it works, badges, profile, sign in/up, write with us |
| 📝 **Content** | Frontend and Backend open. Mobile and DevOps under construction |
| 🗺️ **Next** | Deployment, i18n |

<br>

## ✍️ Write with us

devio is free, and we can't pay authors. We're looking for people who are willing to spend some of their free time on a chapter, as much or as little as they like.
AI is welcome, as long as you check it: run every code example, verify facts against the docs, and rewrite it the way you'd explain it to a friend.

Write to us on Telegram or open an issue.

<br>

---

<div align="center">

<sub>Built at night 🌙</sub>

</div>