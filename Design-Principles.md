# Goals & Principles
- **Solo‑friendly:** minimal moving parts, boring tech, fast local dev.
- **Open source:** clear boundaries, easy to contribute, typed contracts.
- **Home‑hostable:** runs on a single box via Docker Compose + Caddy.
- **Mobile‑ready:** React Native can reuse types, schemas, and API client.
- **Privacy‑first:** mentor access is opt‑in and enforced across layers.

---

## 1) Stack (PERN)
**Frontend:** React 18 + TypeScript, Vite, React Router, Tailwind, shadcn/ui, TanStack Query, RHF + Zod, Recharts.  
**Backend:** Node.js (Fastify + TypeScript), Zod route schemas, Drizzle ORM (+ drizzle‑kit), BullMQ + Redis (jobs), Nodemailer (SMTP), Pino logging.  
**Database:** PostgreSQL (managed or Docker). Views/materialized views for analytics.  
**Infra:** Docker Compose (api, web, db, redis, mailhog dev, caddy). Caddy terminates TLS + reverse proxy.  
**Contracts:** OpenAPI generated from Fastify + Zod → typed SDK for web (and later mobile).

---

## 2) High‑Level Architecture
```
+--------------------+         HTTPS          +-----------------------+
|  React SPA (Vite)  | <--------------------> |   Caddy Reverse Proxy |
|  Tailwind, Query   |                        |   TLS + routing       |
+---------^----------+                        +-----------^-----------+
          |                                                |
          |  REST (JSON, cookies for web; bearer for RN)   |
          v                                                |
+--------------------+      BullMQ (Redis)      +----------+----------+
| Fastify (Node TS)  | <----------------------> |  Worker Processes   |
| Routes + Services  |  enqueue emails/reminders|  (emails, reminders)|
+----+-----------+---+                           +----------+----------+
     |           |                                       |
     | Drizzle   | SQL                                   | SMTP
     v           v                                       v
+-------------------------+                     +----------------------+
|      PostgreSQL         |                     |  SMTP Relay/Mailhog  |
| tables, views, matviews |                     |  (Postmark/SendGrid) |
+-------------------------+                     +----------------------+
```

**Request lifecycle (example: submit entry)**  
1. SPA `POST /entries` with `{ mood, emotions, note, privacy }`.  
2. Fastify validates payload (Zod), authorizes user, writes `journal_entries` (+ `entry_emotions`).  
3. Service emits job → `mentor_notifications` if privacy allows and mentor link is **ACTIVE**.  
4. Worker formats email and sends via SMTP (Nodemailer), logs provider id.  
5. SPA invalidates caches (React Query) → dashboard updates instantly.

---

## 3) Feature Map → APIs → Tables (core)
- **Auth** → `/auth/*` → `users`, `auth_email_verifications`, `auth_password_resets`, `auth_magic_links`.
- **Mentor Linking** → `/mentors/*` → `mentor_links`.
- **Entries (Default Form)** → `/entries/*` → `journal_entries`, `emotion_tags`, `entry_emotions`.
- **Forms & Assignments** → `/forms/*`, `/form-assignments` → `forms`, `form_fields`, `form_field_options`, `form_assignments`.
- **Form Responses** → `/form-responses/*` → `form_responses` (JSONB payloads, `entry_date`).
- **Reminders** → `/reminders/*` → `reminder_schedules`, `notification_preferences`.
- **Notifications** → `/notifications/*`, `/webhooks/*` → `mentor_notifications`.
- **Dashboards** → `/stats/me/*`, `/mentor/*` → views: `aggregate_daily_mood` (matview), `privacy_projected_entries` (view).
- **Admin** → `/admin/*` → config & oversight (**no raw private content**).

---

## 4) Monorepo Layout (feature‑first, but separable later)
```
aleya/
├─ apps/
│  ├─ web/            # React SPA
│  └─ api/            # Fastify API + Workers
├─ packages/
│  ├─ shared/         # zod schemas, enums, tiny utils (isomorphic)
│  └─ client/         # generated OpenAPI SDK consumed by web (and RN later)
├─ infra/
│  ├─ docker/         # Dockerfiles
│  ├─ compose/        # docker-compose.dev/prod.yml
│  └─ caddy/          # Caddyfile, cert storage
├─ .env.example
├─ pnpm-workspace.yaml  # (or npm/yarn workspaces)
└─ README.md
```
**Why this shape?**
- Keeps frontend and backend independent yet versioned together.  
- `packages/shared` guarantees one source of truth for validation/types.  
- `packages/client` is generated → no hand‑written HTTP clients.

---

## 5) Backend Structure (Fastify + TS + Drizzle) — module per feature
```
apps/api/
├─ src/
│  ├─ app.ts                   # fastify instance, plugins, route registration
│  ├─ server.ts                # bootstrap server + workers
│  ├─ config/
│  │  ├─ env.ts                # zod-validated env (ports, db, redis, smtp)
│  │  └─ constants.ts
│  ├─ db/
│  │  ├─ drizzle/
│  │  │  ├─ schema/            # 1 file per table/view
│  │  │  │  ├─ users.ts
│  │  │  │  ├─ mentor_links.ts
│  │  │  │  ├─ journal_entries.ts
│  │  │  │  ├─ emotion_tags.ts
│  │  │  │  ├─ entry_emotions.ts
│  │  │  │  ├─ forms.ts
│  │  │  │  ├─ form_fields.ts
│  │  │  │  ├─ form_field_options.ts
│  │  │  │  ├─ form_assignments.ts
│  │  │  │  ├─ form_responses.ts
│  │  │  │  ├─ reminder_schedules.ts
│  │  │  │  ├─ notification_preferences.ts
│  │  │  │  ├─ mentor_notifications.ts
│  │  │  │  ├─ aggregate_daily_mood.view.ts
│  │  │  │  └─ privacy_projected_entries.view.ts
│  │  │  ├─ migrations/
│  │  │  └─ index.ts            # db connection factory
│  ├─ plugins/                  # fastify plugins
│  │  ├─ cors.ts
│  │  ├─ cookie.ts
│  │  ├─ rateLimit.ts
│  │  └─ swagger.ts             # OpenAPI from zod schemas
│  ├─ auth/                     # cross-cutting auth
│  │  ├─ tokens.ts              # sign/verify JWT, rotation
│  │  ├─ password.ts            # argon2 helpers
│  │  └─ guards.ts              # preHandlers: requireAuth/Role
│  ├─ modules/                  # FEATURE MODULES
│  │  ├─ auth/                  # /auth/* (signup, login, magic-link, logout)
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ schemas.ts
│  │  ├─ users/                 # /users/me, /users/me/preferences
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ repo.ts
│  │  ├─ mentors/               # invite, accept, privacy, list
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ repo.ts
│  │  ├─ entries/               # journal entries CRUD
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ repo.ts
│  │  ├─ forms/                 # admin forms + fields
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ repo.ts
│  │  ├─ formResponses/         # submit + fetch responses
│  │  │  ├─ routes.ts
│  │  │  ├─ service.ts
│  │  │  └─ repo.ts
│  │  ├─ reminders/             # schedules CRUD, next-run calc
│  │  │  ├─ routes.ts
│  │  │  └─ service.ts
│  │  ├─ notifications/         # mentor emails, provider webhooks
│  │  │  ├─ routes.ts           # /notifications/mentor-preview, /webhooks/*
│  │  │  ├─ service.ts
│  │  │  └─ templates/          # tiny HTML + text
│  │  ├─ metrics/               # /stats/me/*, mentor analytics
│  │  │  ├─ routes.ts
│  │  │  └─ service.ts          # SQL with window funcs / views
│  │  └─ admin/                 # admin lists, health
│  │     ├─ routes.ts
│  │     └─ service.ts
│  ├─ jobs/                     # BullMQ setup + workers
│  │  ├─ index.ts               # instantiate queues (emails, reminders)
│  │  ├─ queues/
│  │  │  ├─ emails.queue.ts
│  │  │  └─ reminders.queue.ts
│  │  ├─ workers/
│  │  │  ├─ emails.worker.ts
│  │  │  └─ reminders.worker.ts
│  │  └─ schedulers/
│  │     └─ daily.ts            # node-cron enqueues per reminder_schedules
│  ├─ email/                    # nodemailer transport
│  │  └─ transport.ts
│  ├─ utils/
│  │  ├─ time.ts                # tz helpers, entry_date derivation
│  │  └─ errors.ts              # typed errors → HTTP mapping
│  └─ openapi.ts                # build OpenAPI (for packages/client)
├─ test/                        # vitest + supertest e2e
├─ drizzle.config.ts
└─ package.json
```
**Notes**
- `routes.ts`: wire Fastify endpoints to service functions; attach Zod schemas for validation + OpenAPI.  
- `service.ts`: business logic (privacy checks, mentor link state machine, reminder calculations).  
- `repo.ts`: Drizzle queries only; isolated for unit tests and refactors.  
- Views/materialized views: define via migrations; access via Drizzle SQL when needed.

---

## 6) Frontend Structure (React + Vite + TS) — feature first
```
apps/web/
├─ src/
│  ├─ app/
│  │  ├─ providers.tsx          # QueryClient, Router, Theme
│  │  └─ routes.tsx             # route objects for React Router
│  ├─ features/
│  │  ├─ auth/
│  │  │  ├─ routes/             # /sign-in, /sign-up, /auth/verify-magic
│  │  │  ├─ components/         # <SignInForm/>, <MagicLink/>
│  │  │  ├─ api/                # wraps generated client for /auth/*
│  │  │  └─ schemas/            # zod schemas for forms
│  │  ├─ entries/
│  │  │  ├─ routes/             # /journal, /journal/new
│  │  │  ├─ components/         # <MoodSelector/>, <EmotionChips/>, <EntryCard/>
│  │  │  ├─ api/                # useEntriesQuery/useCreateEntry using SDK
│  │  │  └─ hooks/
│  │  ├─ mentors/
│  │  │  ├─ routes/             # /settings/mentor, /mentor, /mentor/mentees/:id
│  │  │  ├─ components/         # <MenteeList/>, <PrivacyPicker/>
│  │  │  └─ api/
│  │  ├─ reminders/
│  │  │  ├─ routes/             # /settings/reminders
│  │  │  ├─ components/         # <ReminderForm/>
│  │  │  └─ api/
│  │  ├─ metrics/
│  │  │  ├─ routes/             # /dashboard, /mentor (widgets on pages)
│  │  │  ├─ components/         # <StreakWidget/>, <AvgMoodWidget/>, <Trendline/>
│  │  │  └─ api/
│  │  ├─ forms/
│  │  │  ├─ routes/             # /forms, /forms/:id/fill, /admin/forms
│  │  │  ├─ components/         # <FormBuilder/>, <FormFill/>
│  │  │  └─ api/
│  │  ├─ admin/
│  │  │  ├─ routes/             # /admin/users, /admin/mentors
│  │  │  ├─ components/         # <DataTable/>, <ConfirmDialog/>
│  │  │  └─ api/
│  │  └─ profile/
│  │     ├─ routes/             # /settings/profile
│  │     └─ api/                # /users/me, /users/me/preferences
│  ├─ shared/
│  │  ├─ ui/                    # shadcn wrappers: <Button/>, <Card/>, etc.
│  │  ├─ lib/                   # api client, axios adapter, tz helpers
│  │  ├─ hooks/                 # useAuthGuard, usePagination
│  │  ├─ schemas/               # global zod (ids/enums), re-export from packages/shared
│  │  └─ types/
│  ├─ styles/                   # Tailwind config, globals.css
│  └─ main.tsx
└─ package.json
```
**Notes**
- Each feature owns its data access by wrapping the generated SDK with React Query hooks.  
- Form validation uses the same Zod schemas as backend (imported from `packages/shared`).  
- UI primitives live under `shared/ui` to keep feature folders lean.

---

## 7) Shared Types & Generated Client
```
packages/shared/
├─ src/
│  ├─ schemas/      # zod schemas for payloads (auth, entry, reminder, privacy)
│  ├─ enums.ts      # roles, privacy, frequencies
│  └─ index.ts

packages/client/
├─ openapi.json     # emitted by API build
├─ gen/             # generated TS SDK (orval/openapi-typescript-codegen)
└─ index.ts         # tiny wrapper helpers for React Query
```
**Flow**
- API builds its OpenAPI from route schemas.  
- Codegen runs → produces typed SDK.  
- Web imports SDK per feature; mobile can reuse later.

---

## 8) Environments & Secrets
- `.env.example` with all keys.  
- **Web:** `VITE_API_BASE_URL`.  
- **API:** `DATABASE_URL`, `REDIS_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `SMTP_*`.  
- **Dev email:** MailHog; **Prod email:** SMTP relay (Postmark/SendGrid). Sending from home IP is unreliable.

---

## 9) Docker Compose (home‑host sketch)
- **Services:** web (static), api, db (`postgres:16`), redis, mailhog (dev), caddy.  
- **Routing:** Caddy routes `/api/*` → api, `/` → web static.  
- **Volumes:** for db data and caddy certs.  
- **Backups:** optional nightly `pg_dump` via a sidecar.

---

## 10) Auth & Security
- **Sessions:** Access JWT (15m) + Refresh (14d) in HttpOnly cookies (web). Mobile uses bearer.  
- **Password hashing:** argon2. **Rate limits** on `/auth/*`.  
- **RBAC:** `JOURNALER`, `MENTOR`, `ADMIN` gates via route guards.  
- **Privacy:** enforce mentor visibility at service layer **and** in SQL (views) to avoid leaks.  
- **Input validation:** Zod on every endpoint.  
- **CORS:** explicit origin allowlist.

---

## 11) Jobs & Reminders
- `reminders.worker.ts` scans `reminder_schedules` by user timezone; enqueues emails for next run.  
- `emails.worker.ts` sends transactional emails; stores `mentor_notifications` status.  
- `daily.ts` (node‑cron) seeds scan jobs; BullMQ handles retries/backoff.

---

## 12) Analytics & Dashboards
- `aggregate_daily_mood` materialized view for quick avg mood and counts per day.  
- `privacy_projected_entries` SQL view projects mentee entries through privacy rules for mentor dashboards.  
- Metrics module runs SQL with window functions where needed; cacheable via React Query.

---

## 13) Testing Strategy
- **API:** Vitest + Supertest for feature routes; repo/service unit tests.  
- **Web:** Vitest + RTL for components; Playwright for happy paths (sign‑in → add entry → mentor notified).  
- **Fixtures:** seed script under `apps/api/scripts/seed.ts`.

---

## 14) Code Conventions
- Strict TS, `noImplicitAny` on.  
- Feature‑first imports; no cross‑feature imports except through `shared/`.  
- Controllers thin; business logic in `service.ts`; queries in `repo.ts`.  
- Pull request checklist: tests pass, migrations included, OpenAPI updated.

---

## 15) Mobile Readiness (later)
- React Native (Expo) can import from `packages/shared` for schemas and from `packages/client` for the SDK.  
- Auth uses bearer tokens; screens mirror web features where sensible.

---

## 16) What to build first (order)
1. Auth (signup/login/magic link) + `/users/me`.  
2. Entries (new + list) + emotions seed.  
3. Reminders (user timezone) + email sending.  
4. Mentor linking + notifications (respect privacy).  
5. Dashboards (streak, averages, trendline via matview).  
6. Admin forms (basic create/publish) → assignments → form responses.

---

## 17) Trade‑offs / Rationale
- **TypeScript:** adds a build step but pays off with shared types & safer refactors.  
- **Drizzle over Prisma:** smaller runtime, SQL‑first, great DX; Prisma would also work.  
- **React SPA (Vite) over SSR:** simpler home hosting; can add PWA later for offline.  
- **BullMQ:** reliable reminder/email delivery; Redis is lightweight and common.  
- **SQL views:** defense‑in‑depth for privacy; keeps mentor dashboards fast and correct.

---

## 18) Glossary (entities)
- **Journal Entry:** `mood(1–5)`, `emotions[]`, `note?`, `privacy`.  
- **Privacy modes:** `MOOD_ONLY`, `SUMMARY`, `FULL`.  
- **Mentor Link:** mentee ↔ mentor with status `PENDING/ACTIVE/REVOKED`.  
- **Reminder Schedule:** `DAILY/WEEKLY` + hour/minute + weekday + tz.
