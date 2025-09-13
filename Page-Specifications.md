_This document contains **mobile-first wireframes** for all identified screens in Aleya, covering Journaler, Mentor, and Admin flows. Colors follow the light greenish theme defined via Tailwind tokens. Wireframes align with the Frontend Spec (screen inventory, components, navigation, and interaction patterns)._

---

## 1) Authentication & Account

### 1.1 Sign In / Magic Link (`/sign-in`)
```
┌───────────────────────────────┐
│   LOGO                        │
│   "Journal. Grow. Share."     │
├───────────────────────────────┤
│ [ Email ________________ ]    │
│ [ Password ____________ ⦿]    │
│ (eye toggle)                  │
│ [ Sign in ]                   │
│ or                            │
│ [ Send me a magic link ]      │
│ Forgot password?              │
│ Create an account →           │
└───────────────────────────────┘
```
**Components:** `<TextInput/>`, `<PasswordInput/>`, `<Button/>`, `<ResendButton/>`, `<Toast/>`  
**Interaction Flow:** Matches Frontend Spec (toast + inline errors, resend cooldown, offline banner).

### 1.2 Sign Up (`/sign-up`)
```
┌───────────────────────────────┐
│   LOGO                        │
│   "Create your Aleya account" │
├───────────────────────────────┤
│ [ Email ________________ ]    │
│ [ Password ____________ ]     │
│ [ Confirm Password _____ ]    │
│ Role: (Journaler | Mentor | Admin) ⦿ │
│ [ Timezone ▼ ]                │
│ [ Create Account ]            │
└───────────────────────────────┘
```
**Components:** `<TextInput/>`, `<PasswordInput/>`, `<TimezonePicker/>`, `<Button/>`  
**Interaction Flow:** Inline validation; redirect by role after `/users/me` check.

### 1.3 Verify Magic Link (`/auth/verify-magic`)
```
[✓] Success! Redirecting…
[✗] Link expired → [Resend link]
```
**Behavior:** Auto-redirect after 3s (as spec).

### 1.4 Password Reset (`/auth/reset-request` → `/auth/reset`)
```
Request: [ Email _________ ] [ Send Reset Link ]

Reset:   [ New password ____ ]
         [ Confirm password ]
         [ Save ]
```
**Notes:** Uses inline error surfaces per spec.

### 1.5 Re-authenticate (`/auth/reauth`)
Ensures drafts are safe before sensitive actions (per spec).

### 1.6 Account Deletion Confirm (`/settings/profile/delete-confirm`)
Two-step confirm matches destructive action pattern in spec.


## 2) Journaler Screens

### 2.1 New Journal Entry (`/journal/new`)
- **MoodSelector:** (😀 😐 😔 😢 😡)  
- **EmotionChips:** `[happy] [anxious] [calm]`  
- `<TextArea Note>`  
- Inputs: `Sleep / Energy / Activities`  
- **PrivacyPicker:** (Mood \| Summary \| Full)  
- **Primary Action:** `[ Save Entry ]`  

**Interaction Flow:** Keyboard shortcut `1–5`; Save → `POST /entries`; success toast.

### 2.2 Journal List (`/journal`)
```
FiltersBar: [ Today • 7d • 30d ] + EmotionFilter
-----------------------------------
| <EntryCard/>  Sept 12  😀 Note… |
| ⋮ KebabMenu (Edit/Privacy/Delete)|
-----------------------------------
FAB: + New Entry
```
**Notes:** Matches spec—date pills, emotion filter, pagination, skeleton loaders.

### 2.3 Forms Hub & Fill (`/forms`, `/forms/:id/fill`)
- Shows **GLOBAL** + **ASSIGNED** forms.
- Uses `<FormBuilder/>` render for fill.

### 2.4 Journaler Dashboard (`/dashboard`)
- Widgets: `<StreakWidget/>`, `<AvgMoodWidget/>`, `<Trendline/>`  
- Simple trendline + averages as per spec.

### 2.5 Settings – Profile (`/settings/profile`)
- Includes avatar and timezone via `<TimezonePicker/>`.

### 2.6 Settings – Reminders (`/settings/reminders`)
- Uses `<TimezonePicker/>`, toggle, save.

### 2.7 Settings – Mentor Link (`/settings/mentor`)
- Invite mentor; set privacy via `<PrivacyPicker/>`.

### 2.8 Mentor Invite Acceptance (`/mentors/accept`)
- Success state → CTA back to dashboard.



## 3) Mentor Screens

### 3.1 Mentor Dashboard (`/mentor`)
- `<SearchInput/>` + **FiltersBar** (7d, 30d, Low mood)  
- `<MenteeList/>` rows with ⋮ actions  
**Notes:** Row actions include **Assign Forms** and **Change Privacy**.

### 3.2 Mentee Detail (`/mentor/mentees/:id`)
- Shows projected entries with `<PrivacyBadge/>`.

### 3.3 Mentor Alerts (`/mentor/alerts`)
- Uses `<AlertList/>` component.



## 4) Admin Screens

### 4.1 Admin – Users (`/admin/users`)
- Uses `<DataTable/>` with sticky header, sort, pagination.

### 4.2 Admin – Mentors (`/admin/mentors`)
- Review, approve/reject with `ConfirmDialog`.

### 4.3 Admin – Forms (`/admin/forms`)
- List with row actions; **Create Form** CTA.

### 4.4 Admin – Form Detail (`/admin/forms/:id`)
- `<FormBuilder/>` UI: add fields, reorder, publish/archive.



## 5) Global / Shared Screens

### 5.1 Email Preferences (`/email-preferences`)
- Opt-ins, unsubscribe token.

### 5.2 Legal Pages (`/legal/terms`, `/legal/privacy`)
- Static stubs.

### 5.3 Error Screens (`/404`, `/500`)
- Friendly messages with CTAs.

### 5.4 Maintenance/Offline Banner
- Global overlay; disables destructive actions.

### 5.5 Dev – Email Preview (`/dev/notifications/mentor-preview`)
- Dev/admin-only; used for testing notifications.



## 6) Navigation Alignment
- **Journaler:** Tabs → `Journal` \| `Dashboard` \| `Settings` + FAB (+Entry).  
- **Mentor:** Tabs → `Mentees` \| `Dashboard` \| `Settings`.  
- **Admin:** Tabs → `Users` \| `Mentors` \| `Forms` \| `Settings`.  
- **Unauth:** `Sign In` \| `Sign Up`.


## 7) Theme (Light Green)
- `--brand-500: #47b883` (primary buttons)  
- Accents: `brand-50` backgrounds  
- Links: `brand-700` with underline on focus




