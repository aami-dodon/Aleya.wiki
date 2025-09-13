# Aleya – API Specification

This document mirrors the format of the Database Tables document, starting with a summary table of APIs, followed by detailed descriptions for each.

## APIs Summary (ordered by flow)

| # | API Group | Endpoint(s) |
|---:|---|---|
| 1 | Authentication | `/auth/signup`, `/auth/login`, `/auth/magic-link`, `/auth/verify-magic`, `/auth/logout` |
| 2 | Password Management | `/auth/password/reset-request`, `/auth/password/reset` |
| 3 | Users | `/users/me` (GET, PATCH), `/users/me/preferences` (GET, PATCH) |
| 4 | Mentor Linking | `/mentors/invite`, `/mentors/accept`, `/mentors`, `/mentors/:id/privacy`, `/mentors/:id` |
| 5 | Journal Entries | `/entries` (POST, GET), `/entries/:id` (GET, PATCH, DELETE) |
| 6 | Forms & Assignments | `/forms`, `/forms/:id`, `/forms/:id/fields`, `/form-assignments` |
| 7 | Form Responses | `/form-responses` (POST, GET), `/form-responses/:id` |
| 8 | Emotions & Activities | `/emotions`, `/activities` |
| 9 | Reminders | `/reminders` (POST, GET, PATCH, DELETE) |
| 10 | Notifications | `/notifications/mentor-preview`, `/webhooks/postmark/events` |
| 11 | Journaler Dashboard | `/stats/me/overview`, `/stats/me/streak` |
| 12 | Mentor Dashboard | `/mentor/mentees`, `/mentor/mentees/:id/entries`, `/mentor/alerts` |
| 13 | Privacy Settings | `/privacy/settings` (GET, PATCH) |
| 14 | Admin | `/admin/users`, `/admin/mentors`, `/admin/forms`, `/admin/health` |

## API Details

### 1. Authentication
- **POST** `/auth/signup` → Create new account (Journaler, Mentor, or Admin).
- **POST** `/auth/login` → Authenticate via email + password.
- **POST** `/auth/magic-link` → Request passwordless login link.
- **POST** `/auth/verify-magic` → Verify token, establish session.
- **POST** `/auth/logout` → Invalidate session/JWT.

### 2. Password Management
- **POST** `/auth/password/reset-request` → Trigger reset email.
- **POST** `/auth/password/reset` → Update password using valid token.

### 3. Users
- **GET** `/users/me` → Fetch profile of current user.
- **PATCH** `/users/me` → Update profile (name, timezone, avatar).
- **GET** `/users/me/preferences` → Retrieve notification/reminder preferences.
- **PATCH** `/users/me/preferences` → Update preferences.

### 4. Mentor Linking
- **POST** `/mentors/invite` → Journaler invites a mentor (email).
- **POST** `/mentors/accept` → Mentor accepts invitation.
- **GET** `/mentors` → List linked mentors.
- **PATCH** `/mentors/:id/privacy` → Update what data a mentor can view.
- **DELETE** `/mentors/:id` → Remove mentor link.

### 5. Journal Entries
- **POST** `/entries` → Create entry (default form).
- **GET** `/entries` → List own entries (filters: date range, pagination).
- **GET** `/entries/:id` → Fetch entry.
- **PATCH** `/entries/:id` → Update entry.
- **DELETE** `/entries/:id` → Remove entry.

### 6. Forms & Assignments
- **GET** `/forms` → List available forms (GLOBAL or assigned).
- **POST** `/forms` → Admin creates a new form.
- **GET** `/forms/:id` → Fetch form structure.
- **POST** `/forms/:id/fields` → Add fields to form.
- **POST** `/form-assignments` → Mentor assigns form to mentee.
- **GET** `/form-assignments` → List form assignments.

### 7. Form Responses
- **POST** `/form-responses` → Submit completed form.
- **GET** `/form-responses` → List submissions by user.
- **GET** `/form-responses/:id` → Fetch response.

### 8. Emotions & Activities
- **GET** `/emotions` → List available emotion tags.
- **GET** `/activities` → List suggested activities (optional taxonomy).

### 9. Reminders
- **POST** `/reminders` → Create reminder.
- **GET** `/reminders` → List reminders.
- **PATCH** `/reminders/:id` → Update reminder.
- **DELETE** `/reminders/:id` → Delete reminder.

### 10. Notifications
- **POST** `/notifications/mentor-preview` → Preview mentor notification (dev/test).
- **POST** `/webhooks/postmark/events` → Provider webhook endpoint.

### 11. Journaler Dashboard
- **GET** `/stats/me/overview` → Summary of streaks, averages, trends.
- **GET** `/stats/me/streak` → Current streak status.

### 12. Mentor Dashboard
- **GET** `/mentor/mentees` → List mentees, recent activity.
- **GET** `/mentor/mentees/:id/entries` → Entries with privacy applied.
- **GET** `/mentor/alerts` → List red-flag alerts.

### 13. Privacy Settings
- **GET** `/privacy/settings` → View default privacy.
- **PATCH** `/privacy/settings` → Update privacy.

### 14. Admin
- **GET** `/admin/users` → List users.
- **GET** `/admin/mentors` → List mentors.
- **POST** `/admin/forms` → Create/manage forms.
- **GET** `/admin/health` → System health and version.

## Notes
- **Auth:** JWT-based, refreshable sessions.
- **Pagination:** `page`, `limit` or cursor supported.
- **Timestamps:** All UTC ISO-8601; reminders store local schedule + timezone.
- **Errors:** Standardized Problem+JSON format.
- **Privacy:** Mentor endpoints enforce projected views (no direct access to raw journal entries).
- **Admin:** Cannot view journal entry text directly; only form configuration and oversight.

