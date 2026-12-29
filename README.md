# PSMM — Personal Social Media Manager

PSMM is an in-progress personal assistant for planning, drafting, and publishing social content for **personal accounts**. A user sets a brand profile, turns one idea into platform-specific drafts, reviews those drafts, and can queue a Facebook post through a background worker.

This repository is a working Next.js application. Several screens and pipelines are implemented; AI generation, Facebook publishing, and later platforms are still incomplete or depend on extra credentials.

## What it is

The product is built around one workflow:

1. Create an account and complete brand onboarding.
2. Capture an idea in Content Studio.
3. Generate platform-specific draft versions.
4. Review, approve, and schedule or publish the Facebook version.

Target platforms in the product plan are Facebook, Instagram, LinkedIn, YouTube, and TikTok. Publishing is currently implemented for Facebook only.

## Current status

**In progress.** The app shell, authentication, brand profile, dashboard, and several content tools are in the codebase. Treat AI output and live publishing as unfinished until they are configured and verified in your own environment.

| Area | Status |
|------|--------|
| Email/password auth, onboarding, brand profile | Implemented |
| Dashboard goals, streak, special days, sports widget | Implemented |
| Content Studio, inbox, weekly planner, research screens | UI and server actions exist; generation requires `OPENAI_API_KEY` |
| Draft review, approve, schedule | Implemented |
| Facebook session import and Playwright publish queue | Implemented in code; needs a connected Facebook session, Redis, and Playwright Chromium |
| Instagram, LinkedIn, YouTube, TikTok publishing | Not available yet (shown as locked in the UI) |
| Comment inbox, analytics, quote cards, approve-from-Telegram | Planned; not implemented |

AI features in the current code include idea adaptation, voice transcription, URL summarization, weekly plan generation, and RSS-based idea suggestions. They call OpenAI and should not be treated as finished production features. Screenshots below were captured from a local run **without** an OpenAI key, so they show the real UI rather than generated posts.

## Screenshots

Captured from a local run of this repository.

### Dashboard

Posting goals, streak, occasion countdown, and platform connection status.

![PSMM dashboard](docs/screenshots/dashboard.png)

### Brand onboarding

Profile, niche, audience, and voice settings used later for draft generation.

![PSMM brand onboarding](docs/screenshots/onboarding.png)

### Content Studio

One idea, optional voice or URL import, caption template, and target platforms.

![PSMM Content Studio](docs/screenshots/content-studio.png)

### Platforms

Facebook personal-account connection. Other platforms are listed as future work.

![PSMM platforms page](docs/screenshots/platforms.png)

### Settings

Emergency pause for automation, optional Telegram chat ID, and brand profile editing.

![PSMM settings](docs/screenshots/settings.png)

## What currently works

- Register and sign in with email and password (NextAuth credentials).
- Complete onboarding and edit the brand profile later in Settings.
- View today’s and tomorrow’s posting targets, post streak, upcoming special days, and a sports widget.
- Open Content Studio, Inspiration Inbox, Weekly Batch Planner, Research & Trends, Calendar, Drafts, Platforms, and Settings.
- Save posting goals for today and tomorrow.
- Keep an inspiration inbox of notes and links, then turn an item into a draft when OpenAI is configured.
- Review drafts, approve them, and queue or schedule a Facebook publish after approval.
- Pause automation from Settings.
- Receive optional Telegram notifications when a bot token and chat ID are configured.

## Stack

Verified from `package.json`, Prisma schema, and application code:

- **App:** Next.js 16, React 19, TypeScript, Tailwind CSS 4
- **Auth:** NextAuth.js (credentials, JWT sessions), bcrypt
- **Data:** PostgreSQL, Prisma ORM
- **Queue / rate limit:** Redis, BullMQ, ioredis
- **AI (optional at runtime):** OpenAI SDK (`gpt-4o-mini`, Whisper)
- **Publishing:** Playwright for Facebook browser sessions; BullMQ worker in `worker/`
- **Validation:** Zod

## Local setup

Requirements: Node.js, PostgreSQL, and Redis. Docker Compose is included for the databases.

### 1. Install dependencies

```bash
npm install
```

### 2. Start PostgreSQL and Redis

```bash
docker compose up -d
```

### 3. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and set at least:

- `DATABASE_URL` — local default in `.env.example` matches Docker Compose
- `AUTH_SECRET` — `openssl rand -base64 32`
- `REDIS_URL` — `redis://127.0.0.1:6379`
- `AUTH_URL` — `http://localhost:3000` for local development

Optional:

- `OPENAI_API_KEY` — required for AI draft generation, voice transcription, URL import, weekly planning, and RSS idea suggestions
- `ENCRYPTION_KEY` — required in production to encrypt stored Facebook session cookies
- `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` — optional notifications

Do not commit `.env` or real API keys.

### 4. Prepare the database

```bash
npm run db:push
npm run db:seed
```

### 5. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), create an account, and complete onboarding.

For a separate publish worker in production-style setups:

```bash
npm run worker
```

Facebook publishing also needs Playwright Chromium. The deploy/start scripts install it when possible:

```bash
npx playwright install chromium
```

## Useful scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma client and build the app |
| `npm start` | Production start (runs database setup first) |
| `npm run worker` | Start the standalone BullMQ publish worker |
| `npm run db:push` | Push the Prisma schema |
| `npm run db:seed` | Seed special days |
| `npm run db:studio` | Open Prisma Studio |
| `npm run setup:server` | Guided server setup |

## Project layout

```
src/app/            Pages, dashboard routes, and API routes
src/components/     Dashboard and UI components
src/lib/            Auth helpers, OpenAI, queue, publishers, utilities
prisma/             Schema and special-days seed
worker/             Standalone BullMQ worker
docs/screenshots/   Local UI screenshots used in this README
```

The longer product plan lives in [PROJECT_FLOW.md](./PROJECT_FLOW.md). That document describes intended later phases; this README describes the current repository.
