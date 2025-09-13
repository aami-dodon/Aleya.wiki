_This contains **mobile-first wireframes** for all identified screens in Aleya, covering Journaler, Mentor, and Admin flows. Colors follow the light greenish theme defined via Tailwind tokens. Wireframes align with the Frontend Spec (screen inventory, components, navigation, and interaction patterns)._
## Legend & Grid (for ASCII wireframes)

**Grid scale:** 1 unit = 8px (Tailwind spacing: `1 = 0.25rem`). Target mobile width ≈ 360–390px.

**Conventions:**
- Outer box outlines the **screen container**.
- `[ Label ]` represents **inputs**; `(text)` inside describes content.
- **Buttons** use `[ Label ]`; **Kebab menu** uses `⋮`; **Emojis** stand in for mood icons.
- Section dividers inside boxes use `├` and `─` characters.
- **Typography:** Titles `text-lg font-semibold`; body `text-sm`/`text-base`; buttons `font-medium`.

**Spacing guide (Tailwind):**
- Container padding: `p-4` (16px); inner cards: `p-3`.
- Vertical rhythm between fields: `space-y-3` (12px).
- Button min-height: `h-11`; touch targets: **≥ 44px**.
- Card corners: `rounded-xl`; shadows: `shadow-sm` on list items.

**Accessibility notes:**
- Focus rings: `focus:ring-2 focus:ring-brand-500` on interactive elements.
- Icon-only buttons have `aria-label`; link text is underlined on focus.
- Color contrast ratio **≥ 4.5:1**; error text paired with icons and `aria-live="polite"`.

## 1. Authentication & Account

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
┌───────────────────────────────┐
│   Verify Magic Link           │
├───────────────────────────────┤
│ [✓] Success! Redirecting…     │
│                               │
│ [✗] Link expired → [Resend link]│
└───────────────────────────────┘
```
**Behavior:** Auto-redirect after 3s (as spec).

### 1.4 Password Reset (`/auth/reset-request` → `/auth/reset`)
```
┌───────────────────────────────┐
│   Password Reset — Request    │
├───────────────────────────────┤
│ [ Email ____________ ]        │
│ [ Send Reset Link ]           │
└───────────────────────────────┘

┌───────────────────────────────┐
│   Password Reset — Set New    │
├───────────────────────────────┤
│ [ New password _________ ]    │
│ [ Confirm password _____ ]    │
│ [ Save ]                      │
└───────────────────────────────┘
```
**Notes:** Uses inline error surfaces per spec.

### 1.5 Re-authenticate (`/auth/reauth`)
```
┌───────────────────────────────┐
│   Re-authenticate             │
├───────────────────────────────┤
│ [ Password ________________ ] │
│                               │
│ [ Verify ]        [ Cancel ]  │
│ Tip: Use magic link instead → │
└───────────────────────────────┘
```
Ensures drafts are safe before sensitive actions (per spec).

### 1.6 Account Deletion Confirm (`/settings/profile/delete-confirm`)
```
┌───────────────────────────────┐
│   Delete your account?        │
│   This cannot be undone.      │
├───────────────────────────────┤
│ Type your email to confirm:   │
│ [ you@aleya.app __________ ]  │
│                               │
│ [ Delete account ] [ Cancel ] │
└───────────────────────────────┘
```

Two-step confirm matches destructive action pattern in spec.

## 2. Journaler Screens

### 2.1 New Journal Entry (`/journal/new`)
```
┌───────────────────────────────┐
│   New Journal Entry           │
├───────────────────────────────┤
│ Mood: 😀 😐 😔 😢 😡            │
│ Emotions: [happy] [anxious]   │
│           [calm] [+ add]      │
│ Note:                         │
│ ┌───────────────────────────┐ │
│ │ write here...             │ │
│ └───────────────────────────┘ │
│ Sleep [ __ ]h   Energy [1–5]  │
│ Activities: [+ add chips ]    │
│ Privacy: (Mood | Summary | Full)│
│ [ Save Entry ]                 │
└───────────────────────────────┘
```
**Interaction Flow:** Keyboard shortcut `1–5`; Save → `POST /entries`; success toast.

### 2.2 Journal List (`/journal`)
```
┌───────────────────────────────┐
│   Journal                     │
├───────────────────────────────┤
│ [ Today • 7d • 30d ] [😄  😞] │
│ ----------------------------- │
│ Sept 12  😀  Note…       ⋮    │
│ Sept 11  😐  —           ⋮    │
│ Sept 10  😢  "tough…"    ⋮    │
│ ----------------------------- │
│ [ Load more ]                 │
└───────────────────────────────┘
```
**Notes:** Matches spec—date pills, emotion filter, pagination, skeleton loaders.

### 2.3 Forms Hub & Fill (`/forms`, `/forms/:id/fill`)
```
┌───────────────────────────────┐
│   Forms                       │
├───────────────────────────────┤
│ GLOBAL                        │
│  • Daily Check-in        →    │
│  • Gratitude             →    │
│                               │
│ ASSIGNED TO YOU               │
│  • CBT Weekly            →    │
└───────────────────────────────┘

┌───────────────────────────────┐
│   Form: CBT Weekly            │
├───────────────────────────────┤
│ Q1: Scale (1–10)   [ ____ ]   │
│ Q2: Select          [  v  ]   │
│ Q3: Notes           (textarea)│
│                               │
│ [ Save Response ]             │
└───────────────────────────────┘
```


### 2.4 Journaler Dashboard (`/dashboard`)
```
┌───────────────────────────────┐
│   Journaler Dashboard         │
├───────────────────────────────┤
│ ┌───────────────┐ ┌──────────┐ │
│ │ StreakWidget  │ │ AvgMood  │ │
│ │ 🔥 7 days     │ │ 3.8      │ │
│ └───────────────┘ └──────────┘ │
│ ┌────────────────────────────┐ │
│ │ Trendline (30d)            │ │
│ │  ───╮  ╭──╮     ╭─╮        │ │
│ │     ╰──╯  ╰─────╯ ╰───     │ │
│ └────────────────────────────┘ │
└───────────────────────────────┘
```



- Widgets: `<StreakWidget/>`, `<AvgMoodWidget/>`, `<Trendline/>`  
- Simple trendline + averages as per spec.

### 2.5 Settings – Profile (`/settings/profile`)
```
┌───────────────────────────────┐
│   Profile                     │
├───────────────────────────────┤
│ Avatar  [ change ]            │
│ Name     [______________]     │
│ Timezone [ Asia/Kolkata  ▾ ]  │
│                               │
│ [ Save ]                      │
└───────────────────────────────┘
```

- Includes avatar and timezone via `<TimezonePicker/>`.

### 2.6 Settings – Reminders (`/settings/reminders`)
```
┌───────────────────────────────┐
│   Reminders                   │
├───────────────────────────────┤
│ Enable     [  ☐  ]            │
│ Frequency  [ Daily      ▾ ]   │
│ Time       [ 09 : 00 ]        │
│ (Timezone: Asia/Kolkata)      │
│                               │
│ [ Save ]    Next: Tomorrow 9:00│
└───────────────────────────────┘
```

- Uses `<TimezonePicker/>`, toggle, save.

### 2.7 Settings – Mentor Link (`/settings/mentor`)
```
┌───────────────────────────────┐
│   Mentor                      │
├───────────────────────────────┤
│ Invite mentor                 │
│ [ mentor@email.com ______ ]   │
│ [ Send invite ]               │
│                               │
│ Linked mentors                │
│ • Pat M.  Status: ACTIVE   ⋮  │
│   Privacy: (Mood | Summary | Full)│
│   [ Change privacy ] [ Revoke ]   │
└───────────────────────────────┘
```


- Invite mentor; set privacy via `<PrivacyPicker/>`.

### 2.8 Mentor Invite Acceptance (`/mentors/accept`)
```
┌───────────────────────────────┐
│   Accept mentor invitation    │
├───────────────────────────────┤
│ Mentor: Pat M.                │
│                               │
│ [ Accept ]        [ Decline ] │
│ Success → Back to dashboard   │
└───────────────────────────────┘
```


- Success state → CTA back to dashboard.
## 3. Mentor Screens

### 3.1 Mentor Dashboard (`/mentor`)
```
┌───────────────────────────────┐
│   Mentor Dashboard            │
├───────────────────────────────┤
│ [ search… ]  [7d] [30d] [Low] │
│ ----------------------------- │
│ • Alex   🔥 Streak: 5     ⋮   │
│   Last: Sep 12  mood 2        │
│ • Mira   — Streak: 0      ⋮   │
│   Last: Sep 09  mood 4        │
│ ----------------------------- │
│ Row ⋮: Open • Assign • Privacy│
└───────────────────────────────┘

```



- `<SearchInput/>` + **FiltersBar** (7d, 30d, Low mood)  
- `<MenteeList/>` rows with ⋮ actions  
**Notes:** Row actions include **Assign Forms** and **Change Privacy**.

### 3.2 Mentee Detail (`/mentor/mentees/:id`)

```
┌───────────────────────────────┐
│   Mentee — Detail             │
├───────────────────────────────┤
│ Trend (30d)                   │
│  ───╮  ╭──╮     ╭─╮           │
│     ╰──╯  ╰─────╯ ╰───        │
│ ----------------------------- │
│ • Sep 12  😀  Summary…  [PRIV]│
│ • Sep 10  😢  Summary…  [PRIV]│
└───────────────────────────────┘

```
- Shows projected entries with `<PrivacyBadge/>`.

### 3.3 Mentor Alerts (`/mentor/alerts`)
```
┌───────────────────────────────┐
│   Alerts                      │
├───────────────────────────────┤
│ Filters: [Type ▾] [7d] [30d]  │
│ ----------------------------- │
│ LOW_MOOD  Alex  Sep 12   →    │
│  “Avg < 2 over 3 days”        │
│ [ Acknowledge ] [ Resolve ]   │
└───────────────────────────────┘

```


- Uses `<AlertList/>` component.
## 4. Admin Screens

### 4.1 Admin – Users (`/admin/users`)
```
┌───────────────────────────────┐
│   Users                       │
├───────────────────────────────┤
│ Name        Email       Role ⋮│
│ ──────────  ──────────  ───  │
│ Alex A.     a@x.com    JOUR… ⋮│
│ Mira M.     m@y.com    MENT… ⋮│
│ Pat P.      p@z.com    ADMIN ⋮│
│ ----------------------------- │
│ [ Prev ]  Page 1/5   [ Next ] │
└───────────────────────────────┘
```



- Uses `<DataTable/>` with sticky header, sort, pagination.

### 4.2 Admin – Mentors (`/admin/mentors`)
```
┌───────────────────────────────┐
│   Mentors                     │
├───────────────────────────────┤
│ Name    Status    Joined   ⋮  │
│ ─────   ──────    ──────   ─  │
│ Pat M.  APPROVED  Sep 02  ⋮   │
│ Lee R.  PENDING   Sep 11  ⋮   │
│ ----------------------------- │
│ Row ⋮: Approve • Reject • View│
└───────────────────────────────┘
```

- Review, approve/reject with `ConfirmDialog`.

### 4.3 Admin – Forms (`/admin/forms`)

```
┌───────────────────────────────┐
│   Forms                 [ + ] │
├───────────────────────────────┤
│ Title       Status   Updated ⋮│
│ ─────────   ──────   ─────── ─│
│ Daily CI    PUBLISHED Sep 12 ⋮│
│ CBT Weekly  DRAFT     Sep 11 ⋮│
│ ----------------------------- │
│ Row ⋮: Edit • Duplicate • Pub │
│        /Unpub • Archive       │
└───────────────────────────────┘
```


- List with row actions; **Create Form** CTA.

### 4.4 Admin – Form Detail (`/admin/forms/:id`)
```
┌───────────────────────────────┐
│   Edit Form: CBT Weekly       │
├───────────────────────────────┤
│ [ Add field ▾ ]               │
│ ─ Field: Select   [options]   │
│ ─ Field: Scale    [1..10] ⠿  │
│ (drag handles to reorder)     │
│                               │
│ [ Publish ]      [ Archive ]  │
```



- `<FormBuilder/>` UI: add fields, reorder, publish/archive.
## 5. Global / Shared Screens



### 5.1 Email Preferences (`/email-preferences`)
```
┌───────────────────────────────┐
│   Email Preferences           │
├───────────────────────────────┤
│ [x] Reminders                 │
│ [x] Mentor notifications      │
│ [ ] Product updates           │
│                               │
│ [ Save ]                      │
└───────────────────────────────┘
```
- Opt-ins, unsubscribe token.

### 5.2 Legal Pages (`/legal/terms`, `/legal/privacy`)
```
┌───────────────────────────────┐
│   Terms / Privacy             │
├───────────────────────────────┤
│  long-form markdown content…  │
│                               │
│ [ Back ]                      │
└───────────────────────────────┘
```

- Static stubs.

### 5.3 Error Screens (`/404`, `/500`)
```
┌───────────────────────────────┐
│   404 — Not Found             │
├───────────────────────────────┤
│ The page you’re looking for   │
│ doesn’t exist.                │
│ [ Go Home ]                   │
└───────────────────────────────┘

┌───────────────────────────────┐
│   500 — Something went wrong  │
├───────────────────────────────┤
│ Please try again in a moment. │
│ [ Try Again ]   [ Go Home ]   │
└───────────────────────────────┘
```


- Friendly messages with CTAs.

### 5.4 Maintenance/Offline Banner
```
┌───────────────────────────────┐
│ You’re offline. Changes will  │
│ sync when reconnected.        │
└───────────────────────────────┘
```
- Global overlay; disables destructive actions.

### 5.5 Dev – Email Preview (`/dev/notifications/mentor-preview`)
```
┌───────────────────────────────┐
│   Mentor Email Preview        │
├───────────────────────────────┤
│ [ Generate sample ]           │
│                               │
│ Preview (HTML + Text):        │
│ ┌───────────────────────────┐ │
│ │ <h1>Aleya Update</h1>…    │ │
│ └───────────────────────────┘ │
└───────────────────────────────┘
```

- Dev/admin-only; used for testing notifications.

## 6. Navigation Alignment
- **Journaler:** Tabs → `Journal` \| `Dashboard` \| `Settings` + FAB (+Entry).  
- **Mentor:** Tabs → `Mentees` \| `Dashboard` \| `Settings`.  
- **Admin:** Tabs → `Users` \| `Mentors` \| `Forms` \| `Settings`.  
- **Unauth:** `Sign In` \| `Sign Up`.
## 7. Theme (Light Green)
- `--brand-500: #47b883` (primary buttons)  
- Accents: `brand-50` backgrounds  
- Links: `brand-700` with underline on focus
**✅ Alignment:** Wireframes explicitly match the Frontend Spec: screen coverage, key components (`<MoodSelector/>`, `<EmotionChips/>`, `<PrivacyPicker/>`, `<EntryCard/>`, `<Trendline/>`, `<FormBuilder/>`), navigation patterns, and error/empty states.
## 1.3 Verify Magic Link (`/auth/verify-magic`)
**Wireframe**
```
┌───────────────────────────────┐
│   Verifying your link...      │
│   (spinner)                   │
├───────────────────────────────┤
│  [✓] Success! Redirecting…    │
│      You’ll be taken back     │
│      to the app in 3 seconds. │
│  [ Go now ]                   │
│                               │
│  [✗] Link expired or used.    │
│      Request a new one below. │
│  [ Resend magic link ]        │
└───────────────────────────────┘
```
**Components:** `<Spinner/>`, `<Button/>`, `<Toast/>`  
**Interaction Flow:** On load → verify token → success: set session, redirect; failure: show error + “Resend” action.  
**States:** loading, success, expired/used, network error.  
**A11y:** live region for status; focus on first actionable control.
## 1.4 Password Reset (`/auth/reset-request` → `/auth/reset`)
**Wireframe – Request**
```
┌───────────────────────────────┐
│ Forgot your password?         │
├───────────────────────────────┤
│ [ Email __________________ ]  │
│ [ Send Reset Link ]           │
│ (We’ll email a link if found) │
└───────────────────────────────┘
```
**Wireframe – Reset**
```
┌───────────────────────────────┐
│   Set a new password          │
├───────────────────────────────┤
│ [ New password ____________ ] │
│ [ Confirm password ________ ] │
│ [ Save ]                      │
└───────────────────────────────┘
```
**Components:** `<TextInput/>`, `<PasswordInput/>`, `<Button/>`, `<Toast/>`  
**Interaction Flow:** Request → send email; Reset → validate token, set new password, redirect to sign-in.  
**States:** success banner (“Check your email”), invalid/expired token, rate-limited.  
**A11y:** show inline errors under fields; announce success.
## 1.5 Re‑authenticate (`/auth/reauth`)
**Wireframe**
```
┌───────────────────────────────┐
│ Re-authenticate to continue   │
├───────────────────────────────┤
│ [ Password ________________ ] │
│ [ Verify ]    [ Cancel ]      │
│ Tip: Use magic link instead → │
└───────────────────────────────┘
```
**Components:** `<PasswordInput/>`, `<Button/>`, `<Link/>`  
**Interaction Flow:** Gate sensitive actions (delete account, change email); on success, proceed; on cancel, return to previous screen.
## 1.6 Account Deletion Confirm (`/settings/profile/delete-confirm`)
**Wireframe**
```
┌───────────────────────────────┐
│  Delete your account?         │
│  This cannot be undone.       │
├───────────────────────────────┤
│  Type your email to confirm:  │
│  [ you@aleya.app __________ ] │
│  [ Delete account ] [ Cancel ]│
└───────────────────────────────┘
```
**Components:** `<ConfirmDialog/>`, `<TextInput/>`, `<Button/>`  
**Interaction Flow:** Two-step confirm; success → sign-out + goodbye page; error → inline message.  
**States:** disabled confirm until exact match; spinner on submit.
## 2.1 New Journal Entry (`/journal/new`)
**Wireframe**
```
┌───────────────────────────────┐
│  How are you feeling today?   │
├───────────────────────────────┤
│ Mood: 😀 😐 😔 😢 😡            │
│ Emotions: [happy][anxious][+] │
│ Note:                         │
│ ┌───────────────────────────┐ │
│ │ write here...            │ │
│ └───────────────────────────┘ │
│ Sleep  [__]h  Energy [1–5]   │
│ Activities: [+ add chips ]   │
│ Privacy: (Mood | Summary | ✔ Full)  │
│ [ Save Entry ]                      │
└───────────────────────────────┘
```
**Components:** `<MoodSelector/>`, `<EmotionChips/>`, `<Textarea/>`, `<NumberInput/>`, `<PrivacyPicker/>`, `<Button/>`  
**Interaction Flow:** `1–5` keyboard sets mood; Save → `POST /entries`; on success → toast + navigate back to list; invalid → inline errors.  
**States:** offline draft (queued), saving, saved.  
**A11y:** label inputs; announce validation errors.
## 2.2 Journal List (`/journal`)
**Wireframe**
```
┌───────────────────────────────┐
│  Journal                      │   + (FAB)
├───────────────────────────────┤
│ [ Today • 7d • 30d ] [😄  😞] │
│ ----------------------------- │
│ Sept 12  😀  Note…      ⋮     │
│ Sept 11  😐  —          ⋮     │
│ Sept 10  😢  “tough…”   ⋮     │
│ ----------------------------- │
│ [ Load more ]                 │
└───────────────────────────────┘
```
**Components:** `<FiltersBar/>`, `<EmotionFilter/>`, `<EntryCard/>`, `<KebabMenu/>`, `<Pagination/>`  
**Interaction Flow:** Filter pills → refetch; Kebab → Edit / Change privacy / Delete (confirm).  
**States:** empty state (“No entries yet”), skeleton loaders, error retry.
## 2.3 Forms Hub & Fill (`/forms`, `/forms/:id/fill`)
**Wireframe – Hub**
```
┌───────────────────────────────┐
│  Forms                        │
├───────────────────────────────┤
│ GLOBAL                        │
│  • Daily Check-in       →     │
│  • Gratitude            →     │
│ ASSIGNED TO YOU                 │
│  • CBT Weekly           →     │
└───────────────────────────────┘
```
**Wireframe – Fill**
```
┌───────────────────────────────┐
│  CBT Weekly                   │
├───────────────────────────────┤
│ Q1: Scale (1–10) [____]       │
│ Q2: Select         [ v ]      │
│ Q3: Notes         (textarea)  │
│ [ Save Response ]             │
└───────────────────────────────┘
```
**Components:** `<DataList/>`, `<FormBuilder/>`, field controls (`Select`, `MultiSelect`, `Scale`, etc.)  
**Interaction Flow:** Hub → select form → Fill → `POST /form-responses`; success toast + back to Hub.
## 2.4 Journaler Dashboard (`/dashboard`)
**Wireframe**
```
┌───────────────────────────────┐
│  Your Progress                │
├───────────────────────────────┤
│ [Streak: 🔥 7 days] [Avg: 3.8]│
│ ----------------------------- │
│   Trendline (30d)            │
│  ────╮  ╭──╮     ╭─╮         │
│      ╰──╯  ╰─────╯ ╰───      │
└───────────────────────────────┘
```
**Components:** `<StreakWidget/>`, `<AvgMoodWidget/>`, `<Trendline/>`  
**Interaction Flow:** Date range selector (pills) → refetch; tap points → day detail.  
**States:** empty (no data), loading skeleton.
## 2.5 Settings – Profile (`/settings/profile`)
**Wireframe**
```
┌───────────────────────────────┐
│  Profile                      │
├───────────────────────────────┤
│ Avatar [ change ]             │
│ Name   [______________]       │
│ Timezone [ Asia/Kolkata v ]   │
│ [ Save ]                      │
└───────────────────────────────┘
```
**Components:** `<AvatarUploader/>`, `<TextInput/>`, `<TimezonePicker/>`, `<Button/>`  
**Interaction Flow:** Update → `PATCH /users/me`; toast on success.
## 2.6 Settings – Reminders (`/settings/reminders`)
**Wireframe**
```
┌───────────────────────────────┐
│  Reminders                    │
├───────────────────────────────┤
│ Enable [  ☐ ]                 │
│ Frequency [ Daily ▾ ]         │
│ Time       [ 09 : 00 ]        │
│ (Timezone: Asia/Kolkata)      │
│ [ Save ]   Next: Tomorrow 9:00│
└───────────────────────────────┘
```
**Components:** `<Switch/>`, `<Select/>`, `<TimeInput/>`, `<TimezonePicker/>`, `<Button/>`  
**Interaction Flow:** Save → `POST/PATCH /reminders`; show calculated next send time.
## 2.7 Settings – Mentor Link (`/settings/mentor`)
**Wireframe**
```
┌───────────────────────────────┐
│  Mentor                       │
├───────────────────────────────┤
│ Invite mentor                 │
│ [ mentor@email.com ______ ]   │
│ [ Send invite ]               │
│                               │
│ Linked mentors                │
│ • Pat M.  Status: ACTIVE  ⋮   │
│   Privacy: [Mood | Summary | Full]│
│   [ Revoke ] [ Change privacy ]  │
└───────────────────────────────┘
```
**Components:** `<TextInput/>`, `<ClipboardButton/>` (invite link), `<PrivacyPicker/>`, `<Button/>`  
**Interaction Flow:** Invite → email/link; Change privacy → `PATCH /mentors/:id/privacy`; Revoke → confirm.
## 2.8 Mentor Invite Acceptance (`/mentors/accept`)
**Wireframe**
```
┌───────────────────────────────┐
│  Accept mentor invitation     │
├───────────────────────────────┤
│ Mentor: Pat M.                │
│ [ Accept ] [ Decline ]        │
│ Success → Back to dashboard   │
└───────────────────────────────┘
```
**Components:** `<Card/>`, `<Button/>`  
**Interaction Flow:** Verify token; Accept → link ACTIVE; Decline → discard.
## 3.1 Mentor Dashboard (`/mentor`)
**Wireframe**
```
┌───────────────────────────────┐
│  Mentees                      │
├───────────────────────────────┤
│ [search…] [7d][30d][Low mood] │
│ ----------------------------- │
│ • Alex  🔥 Streak: 5   ⋮      │
│   Last: Sep 12  mood 2        │
│ • Mira  — Streak: 0    ⋮      │
│   Last: Sep 09  mood 4        │
│ ----------------------------- │
│ Row ⋮: Open • Assign • Privacy│
└───────────────────────────────┘
```
**Components:** `<SearchInput/>`, `<FiltersBar/>`, `<MenteeList/>`, `<KebabMenu/>`  
**Interaction Flow:** Tap → Mentee Detail; Assign → `/form-assignments`; Privacy → quick edit.
## 3.2 Mentee Detail (`/mentor/mentees/:id`)
**Wireframe**
```
┌───────────────────────────────┐
│  Alex — Overview              │
├───────────────────────────────┤
│ [30d Trend]  [Low moods]      │
│ Entries                        │
│  • Sep 12 😀  Summary…  [PRIV]│
│  • Sep 10 😢  Summary…  [PRIV]│
└───────────────────────────────┘
```
**Components:** `<PrivacyBadge/>`, `<Trendline/>`, `<EntryList/>`  
**Interaction Flow:** Respect privacy projection; no raw text if restricted.
## 3.3 Mentor Alerts (`/mentor/alerts`)
**Wireframe**
```
┌───────────────────────────────┐
│  Alerts                       │
├───────────────────────────────┤
│ Filters: [Type ▾][7d][30d]   │
│ • LOW_MOOD  Alex  Sep 12  →   │
│   “Avg < 2 over 3 days”       │
│   [Acknowledge] [Resolve]     │
└───────────────────────────────┘
```
**Components:** `<AlertList/>`, `<FiltersBar/>`, `<Button/>`  
**Interaction Flow:** Acknowledge/Resolve updates state; link to Mentee Detail.
## 4.1 Admin – Users (`/admin/users`)
**Wireframe**
```
┌───────────────────────────────┐
│  Users                        │
├───────────────────────────────┤
│ Name     Email         Role ⋮ │
│ Alex     a@x.com       JOUR…  │
│ Mira     m@y.com       MENT…  │
│ ----------------------------- │
│ Sort • Filter • Pagination    │
└───────────────────────────────┘
```
**Components:** `<DataTable/>`, `<KebabMenu/>`, `<Pagination/>`  
**Row actions:** View, Suspend, Reset password (email link).  
## 4.2 Admin – Mentors (`/admin/mentors`)
**Wireframe**
```
┌───────────────────────────────┐
│  Mentors                      │
├───────────────────────────────┤
│ Name   Status   Joined   ⋮    │
│ Pat M. APPROVED Sep 02   ⋮    │
│ Lee R. PENDING  Sep 11   ⋮    │
└───────────────────────────────┘
```
**Components:** `<DataTable/>`, `<ConfirmDialog/>`  
**Row actions:** Approve, Reject, View profile.
## 4.3 Admin – Forms (`/admin/forms`)
**Wireframe**
```
┌───────────────────────────────┐
│  Forms                        │   [ + Create Form ]
├───────────────────────────────┤
│ Title     Status   Updated ⋮  │
│ Daily CI  PUBLISH  Sep 12 ⋮   │
│ CBT Week  DRAFT    Sep 11 ⋮   │
└───────────────────────────────┘
```
**Components:** `<DataTable/>`, `<Button/>`, `<KebabMenu/>`  
**Row actions:** Edit • Duplicate • Publish/Unpublish • Archive.
## 4.4 Admin – Form Detail (`/admin/forms/:id`)
**Wireframe**
```
┌───────────────────────────────┐
│  Edit Form: CBT Weekly        │
├───────────────────────────────┤
│ [ Add field ▾ ]               │
│ ─ Field: Select  [options]    │
│ ─ Field: Scale   [1..10]      │
│ (drag to reorder)             │
│ [ Publish ] [ Archive ]       │
└───────────────────────────────┘
```
**Components:** `<FormBuilder/>`, `<OptionEditor/>`, `<Button/>`, drag-and-drop handles  
**Interaction Flow:** Autosave draft; publish toggles visibility.
## 5.1 Email Preferences (`/email-preferences`)
**Wireframe**
```
┌───────────────────────────────┐
│  Email Preferences            │
├───────────────────────────────┤
│ [x] Reminders                 │
│ [x] Mentor notifications      │
│ [ ] Product updates           │
│ [ Save ]                      │
└───────────────────────────────┘
```
**Components:** `<Checkbox/>`, `<Button/>`  
**Interaction Flow:** Save → updates `notification_preferences`.
## 5.2 Legal Pages (`/legal/terms`, `/legal/privacy`)
**Wireframe**
```
┌───────────────────────────────┐
│  Terms / Privacy              │
├───────────────────────────────┤
│  long-form text…              │
│  [ Back ]                     │
└───────────────────────────────┘
```
**Components:** `<MarkdownView/>`, `<Button/>`  
**Interaction Flow:** Static; link from Sign In/Sign Up footers.
## 5.3 Error Screens (`/404`, `/500`)
**Wireframe**
```
┌───────────────────────────────┐
│  404 — Not Found              │
│  [ Go Home ]                  │
├───────────────────────────────┤
│  500 — Something went wrong   │
│  [ Try Again ] [ Go Home ]    │
└───────────────────────────────┘
```
**Components:** `<EmptyState/>`, `<Button/>`  
**Interaction Flow:** Buttons navigate or retry fetch.
## 5.4 Maintenance / Offline Banner
**Wireframe**
```
┌───────────────────────────────┐
│  You’re offline. Changes      │
│  will sync when connected.    │
└───────────────────────────────┘
```
**Components:** `<Banner/>`  
**Interaction Flow:** Disables destructive actions; queues safe requests.
## 5.5 Dev — Email Preview (`/dev/notifications/mentor-preview`)
**Wireframe**
```
┌───────────────────────────────┐
│  Mentor Email Preview         │
├───────────────────────────────┤
│  [ Generate sample ]          │
│  Preview: (HTML + Text)       │
└───────────────────────────────┘
```
**Components:** `<Button/>`, `<Card/>`, `<CodeBlock/>`  
**Interaction Flow:** Admin/dev only; never in production build.
## 1.1 Sign In / Magic Link — Blueprint (duplicate for consistency)
**Wireframe**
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
**Notes:** Inline errors; resend cooldown; offline banner.
## 1.2 Sign Up — Blueprint (duplicate for consistency)
**Wireframe**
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
**Notes:** Inline validation; redirect by role after `/users/me`.
## 6. Navigation Alignment — Screen Blueprints

### 6.1 Journaler — Tab Bar
**Wireframe**
```
┌───────────────────────────────┐
│  Page Title                   │
├───────────────────────────────┤
│ (content)                     │
├───────────────────────────────┤
│  Journal   Dashboard   Settings│
│   (●)        (○)         (○)  │
│            [+ Entry FAB]      │
└───────────────────────────────┘
```
**Notes:** FAB visible on Journal screens; hides on modals.

### 6.2 Mentor — Tab Bar
**Wireframe**
```
┌───────────────────────────────┐
│  Page Title                   │
├───────────────────────────────┤
│ (content)                     │
├───────────────────────────────┤
│  Mentees   Dashboard   Settings│
│    (●)       (○)         (○)  │
└───────────────────────────────┘
```
**Notes:** Filters persist between Mentees and Dashboard.

### 6.3 Admin — Tab Bar
**Wireframe**
```
┌───────────────────────────────┐
│  Page Title                   │
├───────────────────────────────┤
│ (content)                     │
├───────────────────────────────┤
│  Users   Mentors   Forms  Settings│
│   (●)      (○)      (○)     (○) │
└───────────────────────────────┘
```
**Notes:** DataTable state (sort/filter) stored in URL params.

### 6.4 Unauth — Entry Points
**Wireframe**
```
┌───────────────────────────────┐
│  Welcome to Aleya             │
├───────────────────────────────┤
│ [ Sign In ]   [ Create account ]│
│ Links: Terms • Privacy         │
└───────────────────────────────┘
```
## 7. Theme (Light Green) — Token Snapshot
**Wireframe**
```
┌───────────────────────────────┐
│  Theme Tokens                 │
├───────────────────────────────┤
│ --brand-500: #47b883          │
│ --brand-700: #2f8a5f          │
│ --surface:   brand-50         │
│ Link: brand-700 underline     │
│ Focus ring: 2px, brand-500    │
└───────────────────────────────┘
```
**Notes:** Prefer system fonts; high-contrast focus states; 8px grid spacing; rounded-xl components.
