* Mirrors the format of the Functionality/DB/API docs: summary table → per‑screen detail. Covers all features described in functionality, database, and API documents (no MVP1 cut). This is a **standalone** doc; do **not** merge with others.*


## Conventions
- **Tech:** React (Next.js App Router), TypeScript, Tailwind CSS, React Query (server‑state), Zod (validation), Radix UI.
- **Routing:** File‑based routes; protected routes gated by auth guard.
- **State:**
  - **Server‑state:** entries, forms, emotions, stats via React Query.
  - **Client‑state:** form inputs, UI flags (toasts, modals).
- **Design tokens:** 4/8 grid; radius `xl`; shadow `md`; font sizes `sm`/`base`/`lg`/`2xl`.
- **Accessibility:** Label every input; keyboard navigable; color contrast **AA**.
- **Error surfaces:** Toast (transient), inline (field), full‑screen (5xx).


## 1. Screen Inventory

| # | Screen | Route | Auth | Purpose |
|---:|---|---|---|---|
| 1 | Sign In / Magic Link | `/sign-in` | Public | Authenticate (email+password or magic link). |
| 2 | Sign Up | `/sign-up` | Public | Create account (role, timezone). |
| 3 | Journal – New Entry | `/journal/new` | Private | Default form (mood, emotions, note) submit entry. |
| 4 | Journal – List | `/journal` | Private | List recent entries; quick add CTA → `/journal/new`. |
| 5 | Settings – Profile | `/settings/profile` | Private | Name, timezone, avatar. |
| 6 | Settings – Reminders | `/settings/reminders` | Private | Manage reminder schedule. |
| 7 | Settings – Mentor Link | `/settings/mentor` | Private | Invite mentor, manage privacy, revoke link. |
| 8 | Dashboard – Journaler | `/dashboard` | Private | Streaks, averages, mood trendlines. |
| 9 | Dashboard – Mentor | `/mentor` | Mentor only | List mentees, progress summaries, alerts. |
|10 | Mentor – Mentee Detail | `/mentor/mentees/:id` | Mentor only | View mentee entries (privacy enforced). |
|11 | Admin – Users | `/admin/users` | Admin only | List/manage users. |
|12 | Admin – Mentors | `/admin/mentors` | Admin only | Review/approve mentors. |
|13 | Admin – Forms | `/admin/forms` | Admin only | Create/manage forms and fields. |
|14 | Dev – Email Preview | `/dev/notifications/mentor-preview` | Private (dev/admin) | Preview notification payload. |


## 2. Global Navigation
- **Unauthenticated:** Logo → **Sign In** / **Sign Up**.
- **Journaler:** Tabs → **Journal** | **Dashboard** | **Settings** (avatar menu: **Sign out**). FAB (mobile) → **+ New Entry** → `/journal/new`.
- **Mentor:** Tabs → **Mentees** | **Dashboard** | **Settings**.
- **Admin:** Tabs → **Users** | **Mentors** | **Forms** | **Settings**.



## 3. API ↔ UI Mapping (examples)

| Feature / Screen | Endpoint(s) |
|---|---|
| Sign In / Sign Up | `/auth/signup`, `/auth/login`, `/auth/magic-link` |
| Verify Magic Link | `/auth/verify-magic` |
| Password Reset | `/auth/password/reset-request`, `/auth/password/reset` |
| Journal New Entry | `POST /entries`, `GET /emotions` |
| Journal List | `GET /entries` |
| Mentor Link | `/mentors/invite`, `/mentors`, `/mentors/:id/privacy` |
| Reminders | `/reminders` |
| Journaler Dashboard | `/stats/me/overview`, `/stats/me/streak` |
| Mentor Dashboard | `/mentor/mentees`, `/mentor/alerts`, `/mentor/mentees/:id/entries` |
| Admin Forms | `/admin/forms` |


## 4. Component Library (core set)

| Component | Purpose | Key Behaviors / Notes |
|---|---|---|
| `<MoodSelector/>` | Choose mood 1–5 with icons & keyboard support | Keys `1–5`; aria‑labels per option; required in `/journal/new`. |
| `<EmotionChips/>` | Multi‑select emotions from `/emotions` | Typeahead; max chips configurable; emits array of IDs. |
| `<PrivacyPicker/>` | Set entry privacy | `MOOD_ONLY` / `SUMMARY` / `FULL`; tooltip explains scope. |
| `<EntryCard/>` | Display entry in list | Shows mood, date, snippet; kebab: Edit • Privacy • Delete. |
| `<StreakWidget/>` | Show current streak | Uses `/stats/me/streak`; shows 🔥 when >0. |
| `<AvgMoodWidget/>` | Average mood for window | From `/stats/me/overview`; supports 7/30d. |
| `<Trendline/>` | Mood trendline | Simple line; tap point → day detail. |
| `<MenteeList/>` | Mentor roster | Name, last activity, streak; row actions in kebab. |
| `<AlertList/>` | Mentor alerts | Types: LOW_MOOD / KEYWORD; acknowledge/resolve. |
| `<FormBuilder/>` | Admin form creation | Add fields, drag reorder; publish/archive controls. |

### 4.1. Supplemental Components (reusable)

| Component | Purpose | Notes |
|---|---|---|
| KebabMenu | 3‑dot row actions | Used in EntryCard, Mentee rows, Forms table. |
| ConfirmDialog | Destructive confirmation | Title/desc; async confirm; focus trap. |
| Pagination | Page buttons or **Load more** | Cursor/page modes; shows total if available. |
| FiltersBar | Wrapper for list filters | Hosts DateRangePills, EmotionFilter, SearchInput. |
| DateRangePills | Quick ranges | Today • 7d • 30d; emits range. |
| EmotionFilter | Multi‑select emotion chips | Binds to `/emotions`; shows selected count. |
| PrivacyBadge | Visual privacy label | `MOOD_ONLY` / `SUMMARY` / `FULL`. |
| ClipboardButton | Copy to clipboard | Invite links; toast on copy. |
| ResendButton | Resend email | Disabled during cooldown; shows next allowed time. |
| TimezonePicker | Choose/search timezone | Shows example time (e.g., “9:00 Asia/Kolkata”). |
| Toast | Global feedback toasts | Success / Error / Info; accessible live region. |
| ErrorBoundary | Route/component fallback | “Try again” button; logs error context. |
| Skeleton | Loading placeholders | Cards, rows, and form lines. |
| Modal / Drawer | Overlay containers | Drawer on mobile for menus. |
| EmptyState | Blank‑slate component | Illustration slot + title + help + primary CTA. |
| RoleGate | Conditionally render by role | Journaler/Mentor/Admin guards for UI. |
| DataTable | Table with sticky header | Sort hooks, zebra rows, density modes. |



## 5. Wireframe Notes
- **Journal New:** Mood selector → Emotion chips → Note → Privacy → Save.
- **Mentor Dashboard:** Mentees list with streak + recent entries. Clicking mentee → detail view.
- **Admin Forms:** Table of forms, **Create Form** → add fields dynamically.
- **Dashboards:** Journaler sees streaks + averages + simple trendline. Mentor sees alerts list.

### 5.1. Routes & Edge Screens
- `/auth/verify-magic` — Verify from email; success auto‑redirect (3s) or expired/used with **Resend**.
- `/auth/reset-request` → `/auth/reset` — Password reset request + reset form.
- `/mentors/accept` — Accept mentor invite; success + CTA.
- `/email-preferences` — Self‑serve opt‑ins (reminders, mentor emails, product updates) + unsubscribe token.
- `/legal/terms`, `/legal/privacy` — Lightweight legal stubs.
- `/404`, `/500` — Friendly error pages with **Go Home** / **Try Again**.
- **Maintenance/Offline banner** — Global banner when backend degrades.

### 5.2. List Interactions & Controls
- **Journal (`/journal`)**
  - Filters: Date pills (**Today**, **7d**, **30d**) + Emotion chips (multi‑select).
  - Sorting: Newest first (default).
  - Pagination: Page or **Load more**; skeletons while loading.
  - Entry card kebab: **Edit** • **Change privacy** • **Delete** (with confirm).
- **Mentor – Mentees (`/mentor`)**
  - Search by name/email; filters: **Recent activity** (7d/30d), **Low mood**.
  - Row actions: **Open detail**, **Resend invite**, **Change privacy**, **Assign forms**.
  - Pagination with sticky table header; empty state (“No mentees yet”).
- **Mentor – Alerts (`/mentor/alerts`)**
  - Filters: **Type** (LOW_MOOD/KEYWORD), **Timeframe** (7/30d).
  - Per‑alert actions: **Acknowledge** / **Resolve**; link to mentee detail.
- **Admin – Forms (`/admin/forms`)**
  - Row actions: **Edit** • **Duplicate** • **Publish/Unpublish** • **Archive**.
  - Field editor: **Add field** (type picker), drag to reorder, **Required** toggle.
  - Option editor for select/multiselect (limit options; reorder via drag).

### 5.3. Destructive Actions & Confirmations
- **Delete entry** → modal: “Delete this entry? This can’t be undone.” Buttons: **Delete** (danger) / **Cancel**. Success toast: “Entry deleted.” Offer **Undo** (10s) via optimistic revert.
- **Revoke mentor link** → modal explaining access loss; success toast: “Mentor link revoked.”
- **Archive form (Admin)** → modal; archived forms hidden by default.
- **Delete account** → 2‑step confirm (type email to continue) + redirect to sign‑in.

### 5.4. Toasts, Errors & Empty States (patterns)
- **Toast:** success (green), error (red), info (neutral). Auto‑dismiss 4s; accessible live region.
- **Inline errors** under fields; **Retry** buttons on list‑level failures.
- **Empty states:** clear headline, one‑line help, primary CTA.
- **Offline:** subtle banner + disable destructive actions.

### 5.5. Emails & Deep Links (UI hooks)
- Copy invite link (clipboard), Resend invite (rate‑limited) on Mentor screens.
- Reminders: show **Next send time** (localized, e.g., “Tomorrow 9:00 Asia/Kolkata”). Dev‑only **Test send** button.

### 5.6. Keyboard & Accessibility Extras
- **Global:** Skip‑to‑content link; visible focus rings.
- **Shortcuts:** `1–5` sets mood; `Cmd/Ctrl+Enter` submits entry; `Esc` closes modals.

## 6. Data Models (frontend)

| Model | Fields |
|---|---|
| **Entry** | `id`, `mood` (1–5), `emotions` (list), optional `note`, `privacy` (`MOOD_ONLY` \| `SUMMARY` \| `FULL`), `createdAt` |
| **Emotion** | `id`, `name` |
| **Reminder** | `id`, `frequency` (`DAILY` \| `WEEKLY`), `hour`, `minute`, optional `weekday`, `enabled` |
| **User** | `id`, `email`, optional `name`, `role` (`JOURNALER` \| `MENTOR` \| `ADMIN`), `timezone` |
| **MentorLink** | `id`, `mentorId`, `menteeId`, `status` (`PENDING` \| `ACTIVE` \| `REVOKED`) |
| **Form** | `id`, `title`, `status` (`DRAFT` \| `PUBLISHED` \| `ARCHIVED`), `fields` (array of `FormField`) |



## 7. Notes
- Privacy must be enforced in Mentor dashboards (use `/privacy/settings`).
- Admin cannot see raw journal content (UI must not expose).
- Error, loading, and empty states consistent across journaler, mentor, and admin screens.


## 8. Build Order (UI)
1. Auth screens
2. Journal (New + List)
3. Settings (Profile, Reminders, Mentor)
4. Dashboards (Journaler + Mentor)
5. Admin (Users, Mentors, Forms)



