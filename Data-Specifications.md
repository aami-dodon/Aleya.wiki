# Aleya – Database Tables

_A clean, single source of truth for MVP1 including additional forms. Ordered by real product flow (signup → link mentor → manage forms → assign → submit → notify → dashboard) and normalized section formats._

---

## Tables Summary (ordered by flow)

| # | Table | Purpose |
|---|-------|---------|
| 1 | **users** | Accounts; Journaler, Mentor, Admin are rows here. |
| 2 | **auth_email_verifications** | Verify emails during signup/change. |
| 3 | **auth_password_resets** | Password reset flow. |
| 4 | **auth_magic_links** | Passwordless login. |
| 5 | **mentor_links** | Relationship between mentee ↔ mentor (both in users). |
| 6 | **forms** | Admin‑created/mentor‑assignable questionnaires; includes default journal form. |
| 7 | **form_fields** | Structure (questions) of each form. |
| 8 | **form_field_options** (optional) | Normalized options for SELECT/MULTISELECT fields. |
| 9 | **form_assignments** | Which users can see which ASSIGNED_ONLY forms (mentor‑to‑mentee). |
| 10 | **form_responses** | Submissions for any form (default or custom). |
| 11 | **journal_entries** | Fast path for default journaling features (mood/streaks). |
| 12 | **emotion_tags** | Controlled vocabulary for emotion chips. |
| 13 | **entry_emotions** | Join table for journal_entries ↔ emotion_tags. |
| 14 | **reminder_schedules** | Timezone‑aware reminders per user. |
| 15 | **notification_preferences** | Per‑user email opt‑ins. |
| 16 | **mentor_notifications** | Audit log of notifications sent to mentors. |
| 17 | **aggregate_daily_mood** (matview) | Aggregates for charts (avg mood, counts) by user/date. |
| 18 | **privacy_projected_entries** (view) | Privacy‑enforced projection for mentor dashboards. |
| 19 | **audit_access** (optional) | Track mentor reads/exports for oversight. |
| 20 | **red_flags** (optional) | Low‑mood streaks or keyword alerts. |
| 21 | **system_settings** (optional) | Small key/value for admin‑controlled config. |

---

## 1) users
**Purpose:** Accounts; Journaler, Mentor, Admin are rows here.  
**Key columns:**  
- `id` (uuid, pk)  
- `email` (text, unique)  
- `password_hash` (text, nullable if magic link)  
- `name` (text, optional)  
- `role` (enum: `JOURNALER` \| `MENTOR` \| `ADMIN`)  
- `timezone` (text, default `"UTC"`)  
- `created_at`, `updated_at`  
**Indexes & constraints:** Unique on `email`.  
**Notes:** Minimal PII; least‑privilege access.

---

## 2) auth_email_verifications
**Purpose:** Verify emails during signup/change.  
**Key columns:**  
- `id` (uuid, pk)  
- `user_id` (uuid → `users.id`)  
- `token` (text, unique, hashed)  
- `expires_at` (timestamptz)  
- `used_at` (timestamptz, nullable)  
- `created_at`

---

## 3) auth_password_resets
**Purpose:** Password reset flow.  
**Key columns:**  
- `id` (uuid, pk)  
- `user_id` (uuid → `users.id`)  
- `token` (text, unique, hashed)  
- `expires_at` (timestamptz)  
- `used_at` (timestamptz, nullable)  
- `created_at`

---

## 4) auth_magic_links
**Purpose:** Passwordless login.  
**Key columns:**  
- `id` (uuid, pk)  
- `email` (text)  
- `token` (text, unique, hashed)  
- `redirect_path` (text, nullable)  
- `expires_at` (timestamptz)  
- `used_at` (timestamptz, nullable)  
- `created_at`  
**Notes:** On successful use, upsert/create users if needed.

---

## 5) mentor_links
**Purpose:** Relationship between mentee ↔ mentor (both in users).  
**Key columns:**  
- `id` (uuid, pk)  
- `mentee_id` (uuid → `users.id`)  
- `mentor_id` (uuid → `users.id`)  
- `status` (enum: `PENDING`, `ACTIVE`, `REVOKED`)  
- `created_at`, `updated_at`  
**Indexes & constraints:** `UNIQUE(mentee_id, mentor_id)`; index on `mentor_id`.

---

## 6) forms
**Purpose:** Admin‑created (and mentor‑assignable) questionnaires; includes the default journal form.  
**Key columns:**  
- `id` (uuid, pk)  
- `title` (text)  
- `description` (text, nullable)  
- `status` (enum: `DRAFT` \| `PUBLISHED` \| `ARCHIVED`)  
- `visibility` (enum: `GLOBAL` \| `ASSIGNED_ONLY`)  
  - `GLOBAL` → available to all users  
  - `ASSIGNED_ONLY` → visible via assignment  
- `created_by` (uuid → `users.id`)  
- `created_at`, `updated_at`  
**Indexes:** (`status`), (`visibility`)  
**Notes:** Seed one default form (mood, emotions, note) with `visibility = GLOBAL`.

---

## 7) form_fields
**Purpose:** Structure (questions) of each form.  
**Key columns:**  
- `id` (uuid, pk)  
- `form_id` (uuid → `forms.id`)  
- `type` (enum: `MOOD` \| `EMOTION_TAGS` \| `TEXT` \| `NUMBER` \| `SCALE` \| `BOOLEAN` \| `SELECT` \| `MULTISELECT` \| `DATE` \| `TIME` \| `SLEEP_HOURS` \| `ENERGY` \| `ACTIVITIES` \| `CUSTOM`)  
- `label` (text)  
- `key` (text) — stable machine key used in responses  
- `required` (boolean)  
- `position` (int)  
- `config` (jsonb, nullable) — options, ranges, validations  
**Indexes & constraints:** `UNIQUE(form_id, key)`; index on (`form_id`, `position`).

---

## 8) form_field_options _(optional)_
**Purpose:** Normalized options for `SELECT`/`MULTISELECT` fields.  
**Key columns:**  
- `id` (uuid, pk)  
- `field_id` (uuid → `form_fields.id`)  
- `value` (text)  
- `label` (text)  
- `position` (int)  
**Indexes:** (`field_id`, `position`).

---

## 9) form_assignments
**Purpose:** Which users can see which `ASSIGNED_ONLY` forms (mentor‑to‑mentee).  
**Key columns:**  
- `id` (uuid, pk)  
- `form_id` (uuid → `forms.id`)  
- `mentee_id` (uuid → `users.id`)  
- `mentor_id` (uuid → `users.id`)  
- `status` (enum: `ACTIVE` \| `PAUSED` \| `REVOKED`)  
- `assigned_at`, `updated_at`  
- `start_date` (date, nullable), `end_date` (date, nullable)  
**Indexes & constraints:** `UNIQUE(form_id, mentee_id)` (one active per mentee per form); index (`mentor_id`, `status`); `CHECK`: mentor↔mentee must have `ACTIVE` `mentor_links` at assignment time.

---

## 10) form_responses
**Purpose:** Submissions for any form (default or custom).  
**Key columns:**  
- `id` (uuid, pk)  
- `form_id` (uuid → `forms.id`)  
- `user_id` (uuid → `users.id`)  
- `submitted_at` (timestamptz, default now())  
- `entry_date` (date, derived from user timezone)  
- `payload` (jsonb) — `{ key: value }` per `form_fields.key`  
- `privacy` (enum: `MOOD_ONLY` \| `SUMMARY` \| `FULL`)  
**Indexes & constraints:** (`user_id`, `submitted_at DESC`); optional `GIN` on `payload` for query by answers.  
**Notes:** Enable RLS like `journal_entries`.

---

## 11) journal_entries
**Purpose:** Fast path for default journaling features (mood/streaks). Can coexist with `form_responses`.  
**Key columns:**  
- `id` (uuid, pk)  
- `user_id` (uuid → `users.id`)  
- `mood` (smallint 1–5, CHECK)  
- `note` (text, nullable, encrypted)  
- `privacy` (enum: `MOOD_ONLY` \| `SUMMARY` \| `FULL`)  
- `sleep_hours` (numeric(4,2), nullable)  
- `energy` (smallint 1–5, nullable)  
- `activities` (jsonb, nullable)  
- `summary` (text, nullable)  
- `created_at` (timestamptz)  
- `entry_date` (date)  
**Indexes:** (`user_id`, `created_at DESC`), (`user_id`, `entry_date`)  
**Notes:**  
- **Option A (MVP):** dual‑write default submissions to both `journal_entries` and `form_responses`.  
- **Option B (later):** replace with a view sourced from `form_responses`.

---

## 12) emotion_tags
**Purpose:** Controlled vocabulary for emotion chips.  
**Key columns:**  
- `id` (serial pk)  
- `name` (text, unique)

---

## 13) entry_emotions
**Purpose:** Join table for `journal_entries` ↔ `emotion_tags`.  
**Key columns:**  
- `entry_id` (uuid → `journal_entries.id`)  
- `emotion_id` (int → `emotion_tags.id`)  
**Constraints:** PK (`entry_id`, `emotion_id`).

---

## 14) reminder_schedules
**Purpose:** Timezone‑aware reminders per user.  
**Key columns:**  
- `id` (uuid, pk)  
- `user_id` (uuid → `users.id`)  
- `frequency` (enum: `DAILY` \| `WEEKLY`)  
- `by_hour`, `by_minute`  
- `weekday` (enum, nullable)  
- `enabled` (boolean)  
- `created_at`, `updated_at`

---

## 15) notification_preferences
**Purpose:** Per‑user email opt‑ins.  
**Key columns:**  
- `user_id` (uuid pk → `users.id`)  
- `reminders_email` (bool, default true)  
- `mentor_email` (bool, default true)  
- `product_updates_email` (bool, default false)  
- `created_at`, `updated_at`

---

## 16) mentor_notifications
**Purpose:** Audit log of notifications sent to mentors.  
**Key columns:**  
- `id` (uuid, pk)  
- `entry_id` (uuid → `journal_entries.id`)  
- `mentor_id` (uuid → `users.id`)  
- `visibility_applied` (enum)  
- `status` (enum: `QUEUED` \| `SENT` \| `FAILED`)  
- `provider_message_id` (text)  
- `created_at`

---

## 17) aggregate_daily_mood _(materialized view)_
**Purpose:** Aggregates for charts (avg mood, counts) by user/date.  
**Key columns:**  
- `user_id`  
- `entry_date`  
- `avg_mood`  
- `count_entries`  
**Indexes:** (`user_id`, `entry_date`).

---

## 18) privacy_projected_entries _(view)_
**Purpose:** Privacy‑enforced projection for mentor dashboards.  
**Key columns:**  
- `mentor_id`  
- `mentee_id`  
- `entry_id`  
- `entry_date`  
- `mood`  
- `summary` (nullable)  
- `has_full` (boolean flag)  
**Notes:** Implement as `SECURITY DEFINER` view or function, joining `mentor_links` and filtering by privacy.

---

## 19) audit_access _(optional)_
**Purpose:** Track mentor reads/exports for oversight.  
**Key columns:**  
- `id` (uuid, pk)  
- `actor_user_id` (mentor)  
- `subject_user_id` (mentee)  
- `resource` (e.g., entry id)  
- `action` (enum: `READ` \| `EXPORT`)  
- `created_at`

---

## 20) red_flags _(optional)_
**Purpose:** Low‑mood streaks or keyword alerts.  
**Key columns:**  
- `id` (uuid, pk)  
- `user_id` (uuid → `users.id`)  
- `flag_type` (enum: `LOW_MOOD` \| `KEYWORD` \| `OTHER`)  
- `details` (jsonb)  
- `active` (boolean)  
- `created_at`, `resolved_at` (nullable)

---

## 21) system_settings _(optional)_
**Purpose:** Small key/value for admin‑controlled config.  
**Key columns:**  
- `key` (text pk)  
- `value` (jsonb)  
- `updated_at`

---

## Minimal MVP1 Set (including additional forms)

- **Identity & auth:** `users` (1), `auth_email_verifications` (2), `auth_password_resets` (3), `auth_magic_links` (4)  
- **Relationships:** `mentor_links` (5)  
- **Forms & access:** `forms` (6), `form_fields` (7), `form_assignments` (9), `form_field_options` (8, optional)  
- **Submissions:** `form_responses` (10), `journal_entries` (11), `emotion_tags` (12), `entry_emotions` (13)  
- **Nudges & comms:** `reminder_schedules` (14), `notification_preferences` (15), `mentor_notifications` (16)  
- **Dashboards & privacy:** `aggregate_daily_mood` (17), `privacy_projected_entries` (18)

---

## Line‑by‑line coverage mapping

- **Authentication** → `users`, `auth_email_verifications`, `auth_password_resets`, `auth_magic_links`  
- **Mentor Linking** → `mentor_links` (`PENDING`→`ACTIVE` handshake)  
- **Journal Entry Forms (default + additional)** → `forms`, `form_fields`, `form_assignments`, `form_responses` (plus `journal_entries` for fast default features)  
- **Optional fields (sleep, energy, activities)** → via `form_fields` & `form_responses.payload`; mirrored in `journal_entries`  
- **Reminders** → `reminder_schedules` (+ `notification_preferences` for opt‑outs)  
- **Mentor Notifications** → `mentor_notifications` (privacy applied)  
- **Dashboards** → `aggregate_daily_mood`, `privacy_projected_entries`  
- **Admin: Create & Manage Forms** → `forms`, `form_fields` (and optional `system_settings`)  
- **Safeguards / Flags (later)** → `red_flags`  
- **Admin cannot read private entries** → enforced via views + RLS

---

## Final check for MVP1 completeness
Everything in the spec is represented by a table or view, and the order now mirrors the real user flow from signup to insights.
