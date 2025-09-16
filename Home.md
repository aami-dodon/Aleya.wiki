A journaling and mentorship app that helps people reflect on their emotions, build habits, and grow with guidance.


## 1. Vision & Purpose

**One-liner:** Aleya is a journaling and mentorship app that helps people reflect on their emotions, build habits, and grow with guidance.

**Who is it for?** Individuals who want to journal for self-growth, mentors who want to support them, and administrators who manage the platform.

**Why now / why is it needed?** People today face rising mental health challenges because life is treated in fragments. Advice often pushes only one path—body, mind, work, or spirit—while the rest is ignored. Aleya takes a holistic approach: rooting in self-care, building purpose, branching into learning and relationships, and expressing creativity. Like a tree with roots, trunk, branches, and fruit, life is whole only when all parts work together.



## 2. Users & Roles

### Journaler
- **Goals:** Build a journaling habit, track emotions/mood, see progress.
- **Pain points:** Hard to stay consistent; needs accountability.

### Mentor
- **Goals:** Support mentees, track red flags, encourage consistency.
- **Needs:** Simple dashboards, entry summaries, optional notifications.

### Administrator
- **Goals:** Manage and oversee the platform.
- **Responsibilities:** Configure user journeys, manage journal forms, handle user data securely, monitor performance, and onboard mentors.



## 3. Core Features (MVP)

### Journal Entry Forms
- A collection of customizable forms, not just one template.
- **Default form:** Mood (happy/loved/proud/relaxed/tired/anxious/angry/sad), What caused today's emotions (free text) , What did I learn today (free text).
- **Optional fields:** sleep, energy, activities.
- **Mentor-assigned forms:** mentors can assign additional or specialized forms only after both accept the mentor link.

### Authentication
- Email + password or magic link.

### Mentor Linking
- Invite/select mentor (optional). Mutual-consent handshake.

### Reminders
- Daily/weekly reminders via email.

### Mentor Notifications
- Email summary of mentee’s entry (privacy controlled).

### Dashboards
- **Journaler Dashboard:** streaks, average mood, trendlines, and progress overview.
- **Mentor Dashboard:** mentee list, recent entry highlights, and flags for low moods or red alerts.


## 5. User Flows

### 5.1 Journaler Flow
1. **Sign up & Onboarding** → Create account and profile → Start journaling immediately with the default form (no mentor required).
2. **Explore & Journal** → Fill entries using the default form anytime.
3. **Optionally Choose Mentor** → Search/invite a mentor → Send request.
4. **Mentor Acceptance** → Mentor accepts → Journaler confirms (mutual consent handshake).
5. **Form Assignment (post-accept)** → Mentor can assign additional/custom forms to the journaler.
6. **Complete Forms & Submit Entries** → Journaler fills default and assigned forms → Submits entries.
7. **Mentor Notification Flow** → On submit, mentor is notified according to privacy settings.
8. **Dashboard Review** → Journaler views streaks, mood trends, and progress overview.
9. **Account & Settings Management** → Journaler can update profile, reset password, and delete account if needed.

### 5.2 Mentor Flow
1. **Sign up & Onboarding** → Create profile with expertise, availability, and preferences.
2. **Login & Dashboard Access** → View mentee list, progress summaries, and alerts.
3. **Accept/Decline Requests** → Review incoming mentee requests → Accept to establish mutual link.
4. **Assign Forms (after mutual link)** → Select or customize forms for each journaler.
5. **Track Progress** → View mentee streaks, mood trends, and flagged entries.
6. **Engagement & Feedback** → Provide encouragement, notes, or comments to mentees.
7. **Profile & Reputation** → Maintain profile; can be rated and reviewed by journalers, with ability to respond or appeal.
8. **Account & Settings Management** → Update profile, reset password, and delete account if needed.

### 5.3 Administrator Flow
1. **Sign up & Onboarding** → Create admin account with elevated access.
2. **Login & Dashboard Access** → Manage system-level settings and monitor performance.
3. **Create & Manage Forms** → Build new journal forms with correct fields for mentors to assign to journalers.
4. **Support Mentors** → Onboard new mentors, review their profiles, and provide resources.
5. **Moderation & Escalation** → Handle disputes, flag or suspend abusive mentors, and resolve user complaints.
6. **Platform Oversight** → Ensure data security, manage user data, and track overall platform health.


## 6. Privacy & Controls

- **Data Collection:** Journal entries, profile info, mentor–mentee links, and activity streaks.
- **User Choices:** Journalers decide what mentors see (mood only, summary, or full text).
- **Confidentiality:** Default form data is private unless explicitly shared.
- **Admin Oversight:** Admins manage forms and user journeys but **cannot** view private journal content.
- **Security:** All data stored securely with encryption and access control.
- **Safeguards:** Optional detection for crisis-related keywords to flag emergencies without exposing private details.
- **Lifecycle Management:** Users (journalers and mentors) can deactivate or delete accounts; data is archived or erased accordingly.
- **Notifications:** Support for email, push, or in-app notifications based on user preferences.

## 7. Design Principles (inspired by Aleya’s vision)

- Holistic Layout: Tree-inspired visual metaphors — roots (self-care/journaling), trunk (growth/habits), branches (learning/relationships), and fruits (creative expression).
- Calm Aesthetic: Soft color palette (muted blues/greens, warm neutrals), rounded edges, minimal clutter.
- Accessible & Responsive: Mobile-first design, smooth transitions, readable typography.
