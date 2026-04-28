# FIKT-Jobs — Specification

**Version:** 0.3 (draft)
**Status:** Pre-development
**Owner:** Ilija Jolevski (FIKT, UKLO)
**Repo:** https://github.com/ilijajolevski/fikt-jobs

> **Changes since v0.2:** Block reverted to **employer-only** (matches v0.1 semantics). Seekers get a new **archive thread** action that hides a conversation from their thread list without preventing the employer from sending more messages — useful for ignoring unwanted outreach without escalating to a report. See §4.6 (UC-M6/M7/M10), §6 (THREAD `archivedBy`), §7, and §10.4.

> **Changes since v0.1:** Messaging is no longer tied to applications. Threads are now between two users; either party can initiate (subject to eligibility + a daily quota), and per-thread mute is supported. See §4.6, §6 (THREAD/BLOCK), §7, §8 (`startThread`), and the §10.3 / §10.4 sequence diagrams.

---

## 1. Overview

FIKT-Jobs is a **mobile-only** job board platform connecting **job seekers** with **employers**. Initial release targets **Android**; iOS is planned for v2.

The platform is intentionally narrow in scope: post jobs, apply to jobs, exchange direct messages between seekers and employers, and notify users. There is no separate web app, no public-facing job pages outside the mobile client, and no backend service of our own — **Firebase is the entire backend**.

### 1.1 Primary goals (v1.0)

1. Job seekers can build a profile (structured CV fields + optional uploaded PDF) and define filter preferences for job alerts.
2. Job seekers can browse, search, filter, and apply to active job postings.
3. Employers (one per company in v1) can create and manage job postings for their company and review incoming applications.
4. Either party can initiate a direct message thread (subject to anti-spam rules); employers can block; seekers can archive (hide) unwanted threads.
5. Push notifications are delivered for: new message, new application, application status change, saved-search alerts.
6. The platform is bilingual (Macedonian + English) with a runtime toggle.

### 1.2 Out of scope for v1.0

- iOS client (planned v2)
- Multiple recruiters per company (planned v2)
- Full-text search via Algolia/Typesense (planned v2 — v1 uses Firestore queries)
- Custom screening questions per job (planned v2)
- Public web portal
- In-app payments / featured job promotion
- Video interviews / scheduling
- Resume parsing

### 1.3 Glossary

| Term | Meaning |
|---|---|
| **Seeker** | Job seeker — a user with role `seeker` |
| **Employer** | A user with role `employer`, affiliated with exactly one company in v1 |
| **Company** | A business entity that publishes job postings; owned by exactly one employer in v1 |
| **Posting** | A job opening published by an employer |
| **Application** | A seeker's response to a posting |
| **Thread** | A 1:1 message thread between two users (independent of any application) |
| **Block** | Employer-initiated relationship-level block preventing future messages from a specific seeker (across all threads with that employer) |
| **Archive** | Seeker-initiated, seeker-only action that hides a thread from the seeker's thread list. Does not prevent the employer from sending more messages; new messages auto-unarchive |

---

## 2. Personas

### 2.1 Seeker (Sara)

A student or recent graduate looking for internships and entry-level positions. Browses on the train, applies in 2–3 taps. Wants notifications when matching jobs are posted and when employers reply.

### 2.2 Employer (Erik)

A small-company recruiter who needs to post 1–10 openings per quarter, screen applications quickly, and chat with promising candidates. Verified via email-domain check on signup.

### 2.3 Admin (Ana — FIKT staff)

Lightweight role for v1: flag/remove inappropriate postings, deactivate abusive accounts, run reports. No dedicated admin UI — actions performed via Firebase console using a custom claim. A web admin panel may come in v2.

---

## 3. High-level architecture

```mermaid
flowchart LR
    subgraph Mobile["Mobile clients"]
        A[Android app<br/>Kotlin + Compose]
        I[iOS app<br/>SwiftUI · v2]
    end

    subgraph Firebase["Firebase backend"]
        AUTH[Firebase Auth]
        FS[(Cloud Firestore<br/>eur3)]
        ST[Cloud Storage]
        CF[Cloud Functions<br/>Node 20 / TS]
        FCM[Firebase Cloud<br/>Messaging]
        AN[Analytics]
        CL[Crashlytics]
        RC[Remote Config]
        AC[App Check]
    end

    A -- SDK --> AUTH
    A -- SDK --> FS
    A -- SDK --> ST
    A -- callable --> CF
    A -- token --> FCM
    A -- events --> AN
    A -- crashes --> CL
    A -- config --> RC
    AC -. attest .- A

    I -.-> AUTH
    I -.-> FS
    I -.-> ST

    FS -- triggers --> CF
    ST -- triggers --> CF
    CF -- send --> FCM
    CF -- write --> FS

    classDef future stroke-dasharray: 5 5,opacity:0.6
    class I future
```

**Key architectural principles:**

- **No custom backend.** All server-side logic runs in Cloud Functions triggered by Firestore/Storage events or invoked as HTTPS callables from the client.
- **Firestore is the source of truth.** Clients read/write directly with Security Rules enforcing access control.
- **App Check** protects against client spoofing and bot abuse.
- **Cloud Functions** handle: notification fan-out, denormalized counters, expired-job archival, and email-domain verification.
- **Region:** all resources in `eur3` (europe-west) to keep data within the EU/EEA-aligned region for GDPR-aligned operation.

---

## 4. Use cases

This section enumerates the use cases. Each major flow has a Mermaid sequence diagram in §10.

### 4.1 Authentication & onboarding

- **UC-A1** — Sign up as seeker (email/password or Google)
- **UC-A2** — Sign up as employer (email/password) → claim/create company → verify by email-domain check
- **UC-A3** — Sign in
- **UC-A4** — Reset password
- **UC-A5** — Sign out
- **UC-A6** — Delete account (GDPR-compliant; cascades via Cloud Function)

### 4.2 Seeker — profile

- **UC-S1** — View/edit profile (structured fields)
- **UC-S2** — Upload/replace PDF CV (max 5 MB)
- **UC-S3** — Define job-alert filters (saved searches)
- **UC-S4** — Toggle profile visibility (public to employers / private)

### 4.3 Seeker — discovery & applying

- **UC-S5** — Browse active jobs (paginated feed, default sort: newest)
- **UC-S6** — Search jobs by keyword + filters (location, employment type, posted-since)
- **UC-S7** — View job detail (with company info)
- **UC-S8** — Save/unsave a job
- **UC-S9** — Apply to a job (cover-letter text + auto-attach profile + optional extra file)
- **UC-S10** — View list of own applications and their statuses
- **UC-S11** — Withdraw an application
- **UC-S12** — Receive a job-alert push when a new posting matches saved filters

### 4.4 Employer — company & jobs

- **UC-E1** — Create/edit company profile (logo, website, description, industry, size)
- **UC-E2** — Create new job posting
- **UC-E3** — Edit job posting (only while active and no applications, or limited fields after)
- **UC-E4** — Close (deactivate) a job posting early
- **UC-E5** — View list of own active/expired postings
- **UC-E6** — Renew/repost an expired posting

### 4.5 Employer — applications

- **UC-E7** — View list of applications for a posting (sorted by submission time)
- **UC-E8** — View an individual application (profile snapshot, CV link, cover letter)
- **UC-E9** — Update application status (`new` → `reviewing` → `shortlisted` / `rejected` / `hired`)
- **UC-E10** — Receive a push when a new application arrives

### 4.6 Messaging

- **UC-M1** — Start a new thread with another user
  - From a posting (seeker → employer who posted)
  - From an application detail (employer → seeker who applied)
  - From a public seeker profile (employer → seeker, if profile is public)
- **UC-M2** — Send a text message in a thread
- **UC-M3** — Read messages (read-receipt updated)
- **UC-M4** — Receive push for new message
- **UC-M5** — List all threads (sorted by last activity, archived threads hidden by default for seekers)
- **UC-M6** — Employer blocks seeker (relationship-level; affects all current/future threads with that seeker)
- **UC-M7** — Employer unblocks seeker
- **UC-M8** — Mute notifications for a single thread (without blocking; available to both parties)
- **UC-M9** — Reference a specific application/posting inside a thread (deep-link card rendered in the message list)
- **UC-M10** — Seeker archives a thread (hides from default list; does not stop incoming messages; new messages auto-unarchive)
- **UC-M11** — Seeker un-archives a thread (or views archive folder)

### 4.7 Notifications

- **UC-N1** — Manage notification preferences (per-channel: messages, applications, alerts)
- **UC-N2** — View in-app notification list (latest 50)
- **UC-N3** — Mark notifications as read

### 4.8 Admin (minimal v1)

- **UC-X1** — Flag a posting (any signed-in user)
- **UC-X2** — Admin removes a posting (via Firebase console + custom claim)
- **UC-X3** — Admin deactivates a user

---

## 5. Detailed use-case specifications

> Full pre/post-conditions for each. Trimmed examples below; the rest follow the same template and live in `docs/USECASES.md` when expanded post-design.

### UC-A2 — Employer signup with domain verification

**Actor:** Prospective employer
**Precondition:** No existing account on this email
**Trigger:** Taps "I'm an employer" on signup screen

**Main flow:**
1. User enters company name, work email, password.
2. Client calls `signUpEmployer` callable Cloud Function.
3. Function creates Firebase Auth user with custom claim `role: "employer"` and `verified: false`, and creates a `companies/{companyId}` doc with `ownerUid` and `pendingDomain` set to the email domain.
4. Function sends a verification email via Firebase Auth.
5. User clicks the verification link → Auth user marked `emailVerified`.
6. Auth-blocking trigger / scheduled check promotes `verified: true` on the company document if `email-domain == pendingDomain` and the domain isn't on the public-mailbox blocklist (gmail.com, yahoo.com, etc.).
7. User can now publish jobs.

**Postcondition:** Employer account active, company created (verified or pending).
**Errors:** Domain on blocklist → company stays `pendingDomain`; admin must manually verify.

### UC-S9 — Apply to a job

**Actor:** Authenticated seeker
**Precondition:** Job posting is active (status `active`, `activeUntil > now`); seeker has not previously applied
**Trigger:** Taps "Apply" on job detail

**Main flow:**
1. Client opens the apply sheet showing a profile-completeness check; if incomplete, user is prompted to fill required profile fields first.
2. User writes a cover letter (optional) and may attach an extra file (≤ 5 MB).
3. Client uploads any extra file to `gs://.../applications/{applicationId}/extra.{ext}`.
4. Client writes `applications/{applicationId}` with status `new`, embedded `profileSnapshot` (immutable copy of seeker's profile fields at apply time), `coverLetter`, `extraFileUrl`, `cvUrl` from profile.
5. Cloud Function `onApplicationCreate`:
   - Increments `postings/{postingId}.applicationCount`.
   - Increments seeker's lifetime application counter (analytics-friendly).
   - Sends FCM push to the employer.
   - Logs `application_submitted` analytics event.

**Postcondition:** Application visible to employer; seeker sees it in "My applications" with status `new`.
**Errors:** Posting not active → block at rule level. Duplicate apply → blocked by deterministic `applicationId = {postingId}_{seekerUid}`.

### UC-M1 — Start a new thread

**Actor:** Authenticated seeker or employer
**Precondition:**
- Initiator's email is verified
- For seeker initiator: profile completeness ≥ 60%
- For employer initiator: company is `verified == true`
- Initiator has not been blocked by the recipient
- Initiator has not exceeded the daily new-thread quota (5/day in v1, tunable via Remote Config)
- A thread between these two users does not already exist (if it does, open the existing one)

**Trigger:** Taps "Message" on a posting, application, or public profile

**Main flow:**
1. Client computes `threadId = sortedUids.join("_")` for the two participants (deterministic, prevents duplicates).
2. Client attempts to read `threads/{threadId}`.
3. If exists → open it directly.
4. If not, client calls `startThread` callable Cloud Function with `recipientUid` and an optional `context` payload (`{ kind: "posting" | "application", id: string }`).
5. Function performs all preconditions (block check, quota, eligibility) atomically, then creates `threads/{threadId}` with `participantUids`, `seekerUid`, `employerUid`, denormalised display data, and the optional `initialContextRef`.
6. Function returns the threadId; client navigates to the thread.

**Postcondition:** Thread visible in both users' thread lists; first message UI ready.
**Errors:** Quota exceeded, blocked, recipient ineligible (e.g., unverified company) → callable returns a typed error; client shows a friendly explanation.

### UC-M2 — Send a message

**Actor:** Authenticated user who is a participant in the thread
**Precondition:** Thread exists; sender is in `participantUids`; no block exists in either direction; sender is not deactivated.
**Trigger:** Taps Send

**Main flow:**
1. Client writes `threads/{threadId}/messages/{messageId}` with `senderUid`, `text`, `createdAt`.
2. Cloud Function `onMessageCreate`:
   - Updates `threads/{threadId}` with `lastMessageText`, `lastMessageAt`, `lastMessageSenderUid`.
   - Increments `unreadCount.{recipientUid}`.
   - Sends FCM push to the recipient unless: recipient has muted this thread, recipient has disabled the `messages` channel, or recipient has blocked the sender (defence-in-depth — the rule already blocked the write).

**Postcondition:** Message visible to both parties; recipient gets push (subject to their preferences).
**Errors:** Blocked → security rule rejects with `permission-denied`; client surfaces a generic "Cannot send message" error to avoid disclosing the block to either side.

### UC-M6 — Employer blocks seeker

**Actor:** Employer
**Precondition:** A thread exists between the two, OR the employer is initiating the block from the seeker's profile or an application context.
**Trigger:** Taps "Block" in thread overflow menu or profile menu.

**Main flow:**
1. Client writes `blocks/{employerUid}_{seekerUid}` with `createdAt`, optional `reason`.
2. Security rule for `messages.create` denies any new message writes between these two users in either direction (rule checks `blocks/{employerUid}_{seekerUid}`).
3. All existing threads between this employer and seeker become read-only for both; both parties see a contextual banner.
4. Either party can still read past messages.

**Notes:**
- Block is silent — the seeker is not pushed any notification of the block.
- Only the employer can lift the block (UC-M7).
- A blocked seeker cannot start a new thread with this employer or with any other postings owned by this employer.
- Seekers do not have a block action; their equivalent escape is **archive** (UC-M10), which hides the thread without preventing messages.

### UC-M10 — Seeker archives a thread

**Actor:** Seeker
**Precondition:** Seeker is a participant in the thread.
**Trigger:** Long-press / swipe / overflow menu on a thread row.

**Main flow:**
1. Client writes `threads/{tid}.archivedBy[seekerUid] = true`.
2. The thread no longer appears in the seeker's default "Inbox" list. It can still be found in the "Archived" filter.
3. Push notifications for new messages in this thread continue to be delivered, subject to the seeker's `messages` channel preference and per-thread mute. (Mute is the orthogonal action for stopping notifications.)
4. **Auto-unarchive:** when a new message arrives in an archived thread, the trigger `onMessageCreate` clears `archivedBy[recipientUid]` so the thread reappears in the inbox.

**Postcondition:** Thread hidden from default list, but conversation remains active and reachable.
**Notes:** Archive is intentionally a "hide for now" action, not a "make this stop." If the seeker wants notifications to stop, they mute (UC-M8). If they want messages to stop entirely, they currently have no mechanism — they can only stop applying to that employer's postings or contact admins via the report-posting feature.

---

## 6. Data model (Firestore)

Full reference lives in [DATA_MODEL.md](./DATA_MODEL.md). Summary:

```mermaid
erDiagram
    USER ||--o| SEEKER_PROFILE : has
    USER ||--o| EMPLOYER_PROFILE : has
    USER ||--o{ SAVED_SEARCH : owns
    USER ||--o{ NOTIFICATION : receives
    EMPLOYER_PROFILE ||--|| COMPANY : owns
    COMPANY ||--o{ POSTING : publishes
    POSTING ||--o{ APPLICATION : receives
    SEEKER_PROFILE ||--o{ APPLICATION : submits
    USER ||--o{ THREAD : participates
    APPLICATION ||--o{ THREAD : "may reference"
    THREAD ||--o{ MESSAGE : contains
    USER ||--o{ BLOCK : "issues / receives"

    USER {
        string uid PK
        string email
        string role "seeker | employer | admin"
        string displayName
        string photoUrl
        string locale "mk | en"
        timestamp createdAt
    }
    SEEKER_PROFILE {
        string uid PK
        string headline
        string bio
        list education
        list experience
        list skills
        list languages
        string cvUrl
        bool isPublic
    }
    EMPLOYER_PROFILE {
        string uid PK
        string companyId FK
        string fullName
        string position
    }
    COMPANY {
        string id PK
        string name
        string logoUrl
        string website
        string description
        string industry
        string size
        string ownerUid FK
        bool verified
    }
    POSTING {
        string id PK
        string companyId FK
        string ownerUid FK
        string title
        string description
        string location
        string workMode "onsite|remote|hybrid"
        string employmentType "full|part|intern|contract"
        string salaryRange
        timestamp postedAt
        timestamp activeUntil
        string status "active|expired|closed|removed"
        int applicationCount
    }
    APPLICATION {
        string id PK "{postingId}_{seekerUid}"
        string postingId FK
        string seekerUid FK
        string employerUid FK
        string companyId FK
        string coverLetter
        string cvUrl
        string extraFileUrl
        object profileSnapshot
        string status "new|reviewing|shortlisted|rejected|hired|withdrawn"
        timestamp submittedAt
    }
    THREAD {
        string id PK "= sortedUids.join(_)"
        list participantUids
        string seekerUid
        string employerUid
        string companyId FK
        string lastMessageText
        timestamp lastMessageAt
        string lastMessageSenderUid
        map unreadCount
        map mutedBy
        map archivedBy "seeker-only in v1"
    }
    MESSAGE {
        string id PK
        string senderUid
        string text
        object contextRef "optional posting/application card"
        timestamp createdAt
        bool read
    }
    BLOCK {
        string id PK "{employerUid}_{seekerUid}"
        string employerUid
        string seekerUid
        string reason
        timestamp createdAt
    }
    SAVED_SEARCH {
        string id PK
        string ownerUid
        string keyword
        list locations
        list employmentTypes
        list workModes
        bool alertsEnabled
    }
    NOTIFICATION {
        string id PK
        string ownerUid
        string type
        string title
        string body
        map data
        bool read
        timestamp createdAt
    }
```

### 6.1 Collections

```
/users/{uid}
/users/{uid}/seekerProfile/data        (single doc — keeps profile readable independently)
/users/{uid}/employerProfile/data
/users/{uid}/savedSearches/{searchId}
/users/{uid}/notifications/{notificationId}
/users/{uid}/fcmTokens/{tokenId}

/companies/{companyId}

/postings/{postingId}                   (top-level for cross-company queries)

/applications/{applicationId}           (top-level for cross-cutting employer/seeker queries)

/threads/{threadId}                     (id = sortedUids.join("_"))
/threads/{threadId}/messages/{messageId}

/blocks/{blockId}                       (id = "{employerUid}_{seekerUid}")
```

**Rationale for top-level postings/applications:** seekers query across all companies (`status == 'active'` + filters), and employers query across all of their company's postings. Keeping them top-level avoids `collectionGroup` workarounds and simplifies indexes.

### 6.2 Required composite indexes

| Collection | Fields | Used by |
|---|---|---|
| postings | `status` ASC, `postedAt` DESC | Default feed |
| postings | `status` ASC, `employmentType` ASC, `postedAt` DESC | Filter by type |
| postings | `status` ASC, `workMode` ASC, `postedAt` DESC | Filter by work mode |
| postings | `companyId` ASC, `status` ASC, `postedAt` DESC | Employer's posting list |
| applications | `seekerUid` ASC, `submittedAt` DESC | Seeker's applications |
| applications | `postingId` ASC, `submittedAt` DESC | Employer reads applications for a posting |
| applications | `employerUid` ASC, `status` ASC, `submittedAt` DESC | Employer's inbox |
| threads | `participantUids` array-contains, `lastMessageAt` DESC | User's thread list |
| messages | `createdAt` ASC | Thread view (subcollection, single-field index suffices) |

---

## 7. Security model

Full rules and test scenarios are in [SECURITY_RULES.md](./SECURITY_RULES.md). Summary:

- **App Check** required on every request in production.
- **Custom claims:** `role` (`seeker` | `employer` | `admin`) and `companyId` (for employers) are set by the `signUp*` Cloud Function and refreshed when an employer changes companies (v2).
- **User docs:** owner-only writes; profile read access depends on `isPublic`.
- **Companies:** read-public; write only by `ownerUid`.
- **Postings:** read-public when `status == 'active'`; write only by `ownerUid`. Status transitions enforced by rules + functions.
- **Applications:** create only by authenticated seekers, with deterministic id `{postingId}_{seekerUid}` (prevents duplicates); read by `seekerUid` or `employerUid`; only employer can update status field; only seeker can withdraw.
- **Threads:** create only by `startThread` Cloud Function (validates eligibility, quota, and block state); read by participants; field updates limited to `unreadCount[uid()]→0`, `mutedBy[uid()]` toggles by either party, and `archivedBy[uid()]` toggle by the seeker only.
- **Messages:** create requires `senderUid == uid()`, sender ∈ participants, **no employer block exists** for this (employer, seeker) pair; updates limited to `read` flag flipped to true by the recipient; deletes disabled.
- **Blocks:** create only by the employer party (`uid() == employerUid`, id matches `{uid()}_{seekerUid}`); delete only by the same employer; reads limited to the two parties.
- **Storage:**
  - `users/{uid}/cv.pdf` — write-own, read by self + any employer who has received an application from this seeker (rule checks against `applications` collection).
  - `companies/{companyId}/logo.{ext}` — write by company owner, read public.
  - `applications/{applicationId}/extra.{ext}` — write by application's seeker (during create only), read by seeker + employer.

---

## 8. Cloud Functions

Full contracts in [API_CONTRACTS.md](./API_CONTRACTS.md). Summary:

| Function | Trigger | Purpose |
|---|---|---|
| `signUpEmployer` | HTTPS callable | Create employer + company, set custom claim, kick off domain verification |
| `deleteAccount` | HTTPS callable | GDPR-compliant cascade delete of user data (auth, docs, files, anonymise messages) |
| `startThread` | HTTPS callable | Validate eligibility/quota, create thread atomically (returns existing if any) |
| `onApplicationCreate` | Firestore `applications/{id}` create | Increment posting counter, push to employer, log analytics |
| `onApplicationStatusUpdate` | Firestore `applications/{id}` update | Push to seeker on status change |
| `onMessageCreate` | Firestore `threads/{tid}/messages/{mid}` create | Update thread metadata, push to recipient |
| `onPostingExpiry` | Scheduled (every 1 h) | Mark postings with `activeUntil < now` as `expired` |
| `onSavedSearchMatch` | Firestore `postings` create | Find matching saved searches, push job alerts |
| `onCompanyVerification` | Auth blocking / scheduled | Promote `verified: true` after email-domain check |
| `onUserDelete` | Auth user delete | Belt-and-braces cleanup if `deleteAccount` was bypassed |

All callables enforce App Check and `auth != null`. Triggers run with admin privileges; rules don't apply to them.

---

## 9. Android client architecture

```
android/
└── app/src/main/java/mk/uklo/fikt/jobs/
    ├── App.kt                               # @HiltAndroidApp
    ├── di/                                  # Hilt modules
    ├── data/
    │   ├── remote/                          # Firebase wrappers (Auth, Firestore, Storage)
    │   ├── local/                           # DataStore for prefs; offline cache via Firestore SDK
    │   ├── repository/                      # Repository implementations
    │   └── model/                           # DTOs / Firestore data classes
    ├── domain/
    │   ├── model/                           # Pure domain models
    │   ├── usecase/                         # Use cases (one class per UC where useful)
    │   └── repository/                      # Repository interfaces
    └── ui/
        ├── theme/                           # Material 3 theme, typography, colors
        ├── components/                      # Reusable Composables
        ├── auth/                            # Sign-in, sign-up, role pick
        ├── seeker/
        │   ├── feed/
        │   ├── search/
        │   ├── jobdetail/
        │   ├── apply/
        │   ├── profile/
        │   └── applications/
        ├── employer/
        │   ├── company/
        │   ├── postings/
        │   ├── postingedit/
        │   └── applications/
        ├── messaging/
        │   ├── threads/
        │   └── thread/
        ├── notifications/
        └── settings/
```

**Conventions:**

- **MVVM** — each screen has a `ViewModel` exposing `StateFlow<UiState>` and a `sealed UiEvent`.
- **Navigation Compose** with type-safe routes (kotlinx.serialization).
- **Hilt** for DI, **Coroutines + Flow** for async, **Coil** for images.
- **Material 3** with light/dark themes; brand color from `shared/brand/`.
- **Localization** — string resources in `values/` (EN) and `values-mk/` (Macedonian); locale toggle via in-app setting persisted in DataStore.
- **Offline** — Firestore SDK persistence enabled; UI shows stale-data indicator when offline.
- **App Check** — Play Integrity provider in release, Debug provider locally.

### 9.1 Module structure (single-module for v1)

We start single-module to move fast. Once the codebase grows past ~20k LOC, split into `:core`, `:data`, `:domain`, `:feature-*` modules.

### 9.2 Build variants

- `debug` — points at Firebase emulator suite (host configurable in `local.properties`).
- `release` — points at production Firebase project; minified + R8.

---

## 10. Sequence diagrams

### 10.1 Sign-up flow

```mermaid
sequenceDiagram
    actor U as User
    participant App as Android app
    participant Auth as Firebase Auth
    participant CF as Cloud Functions
    participant FS as Firestore

    U->>App: Pick role (seeker / employer)
    alt Seeker
        U->>App: Email + password (or Google)
        App->>Auth: createUserWithEmailAndPassword
        Auth-->>App: User + idToken
        App->>FS: write users/{uid} with role:"seeker"
        Auth->>U: send verification email
    else Employer
        U->>App: Company name + work email + password
        App->>CF: signUpEmployer(...)
        CF->>Auth: create user, set claim role:"employer"
        CF->>FS: write users/{uid}, companies/{cid} (pendingDomain)
        CF->>Auth: send verification email
        CF-->>App: ok
        U->>Auth: click verification link
        CF->>FS: promote company.verified = true (if domain ok)
    end
    App->>U: Onboarding → home feed
```

### 10.2 Apply to a job

```mermaid
sequenceDiagram
    actor S as Seeker
    participant App as Android app
    participant ST as Cloud Storage
    participant FS as Firestore
    participant CF as Cloud Functions
    participant FCM as FCM
    actor E as Employer

    S->>App: Tap Apply
    App->>App: Profile completeness check
    S->>App: Cover letter + optional extra file
    opt extra file present
        App->>ST: upload applications/{appId}/extra.pdf
        ST-->>App: download URL
    end
    App->>FS: create applications/{postingId_seekerUid}
    Note over FS: rule: posting active && no duplicate && App Check
    FS-->>App: ok
    FS->>CF: onApplicationCreate
    CF->>FS: increment posting.applicationCount
    CF->>FCM: send to employer's tokens
    FCM-->>E: push "New application: {title}"
    E->>App: opens application
```

### 10.3 Messaging

```mermaid
sequenceDiagram
    actor U1 as Initiator
    actor U2 as Recipient
    participant App_1 as Initiator app
    participant App_2 as Recipient app
    participant CF as Cloud Functions
    participant FS as Firestore
    participant FCM as FCM

    U1->>App_1: Tap "Message" on posting / profile / application
    App_1->>FS: read threads/{sortedUids}
    alt thread exists
        FS-->>App_1: existing thread
    else thread does not exist
        App_1->>CF: startThread(recipientUid, contextRef)
        CF->>FS: check blocks, quota, eligibility
        CF->>FS: create threads/{sortedUids}
        CF-->>App_1: threadId
    end
    U1->>App_1: Type + send message
    App_1->>FS: create threads/{tid}/messages/{mid}
    Note over FS: rule: sender ∈ participants &&<br/>no block in either direction
    FS->>CF: onMessageCreate
    CF->>FS: update thread.lastMessage*, unreadCount[U2]++
    CF->>FCM: push to U2 (if unmuted, channel on)
    FCM-->>App_2: notification
    U2->>App_2: Open thread
    App_2->>FS: read messages, set read=true on own unread
    App_2->>FS: unreadCount[U2] = 0
    U2->>App_2: Reply
    App_2->>FS: create message
    FS->>CF: onMessageCreate → push to U1
```

### 10.4 Block flow (employer → seeker)

```mermaid
sequenceDiagram
    actor E as Employer
    participant App as Employer app
    participant FS as Firestore
    actor S as Seeker

    E->>App: Tap Block in thread/profile menu
    App->>FS: create blocks/{empUid}_{seekerUid}
    FS-->>App: ok
    Note over FS: messages.create rule now denies<br/>writes in either direction
    S->>FS: attempt to send message
    FS-->>S: permission-denied
    Note over S: client shows generic<br/>"cannot send" error
    E->>FS: (later) delete blocks/{empUid}_{seekerUid}
    Note over FS: messaging resumes
```

### 10.5 Archive flow (seeker hides a thread)

```mermaid
sequenceDiagram
    actor S as Seeker
    participant App_S as Seeker app
    participant FS as Firestore
    participant CF as Cloud Functions
    actor E as Employer
    participant App_E as Employer app

    S->>App_S: Swipe / long-press thread → Archive
    App_S->>FS: update threads/{tid}.archivedBy[seekerUid] = true
    Note over App_S: thread disappears from default<br/>inbox; visible in Archived filter
    E->>App_E: Send message
    App_E->>FS: create message
    FS->>CF: onMessageCreate
    CF->>FS: clear archivedBy[seekerUid]<br/>(auto-unarchive on new message)
    Note over App_S: thread reappears in inbox<br/>with unread badge
```

### 10.6 Saved-search alert

```mermaid
sequenceDiagram
    actor E as Employer
    participant App_E as Employer app
    participant FS as Firestore
    participant CF as Cloud Functions
    participant FCM as FCM
    actor S as Seeker

    E->>App_E: Publish posting
    App_E->>FS: create postings/{id}
    FS->>CF: onSavedSearchMatch
    CF->>FS: query users/*/savedSearches where alertsEnabled
    CF->>CF: filter by keyword/location/type matches
    loop for each matched seeker
        CF->>FS: write users/{uid}/notifications/{nid}
        CF->>FCM: push to seeker tokens
    end
    FCM-->>S: "New job matches your alert"
```

---

## 11. Notifications

### 11.1 Channels

| Channel id | Purpose | Default |
|---|---|---|
| `messages` | New direct message | ON |
| `applications` | New application (employer) / status change (seeker) | ON |
| `alerts` | Saved-search matches | ON |
| `system` | Account/security notices | ON, non-toggleable |

Each user has per-channel toggles in Settings, persisted on `users/{uid}.notificationPrefs`. Per-thread mute is also supported: writing the user's uid to `threads/{tid}.mutedBy[uid]` suppresses pushes for that one thread without blocking the other party. Seekers additionally have a per-thread **archive** toggle (`threads/{tid}.archivedBy[uid]`) which only hides the thread from the default list — it does not suppress notifications. New messages auto-clear the recipient's archive flag.

### 11.2 Token management

- On sign-in and on token refresh, the client writes `users/{uid}/fcmTokens/{tokenId}` with `token`, `platform`, `lastSeen`.
- On sign-out, the token is removed.
- A scheduled function prunes tokens with `lastSeen` older than 60 days.

---

## 12. Analytics & Crashlytics

Full event taxonomy in [ANALYTICS.md](./ANALYTICS.md). Headline events:

| Event | Properties | Funnel |
|---|---|---|
| `sign_up` | role, method | Activation |
| `profile_completed` | percent | Activation |
| `search_performed` | keyword, filters | Discovery |
| `posting_viewed` | postingId, source | Discovery |
| `application_started` | postingId | Apply funnel |
| `application_submitted` | postingId | Apply funnel |
| `message_sent` | role | Engagement |
| `application_status_changed` | from, to | Employer engagement |
| `notification_opened` | type | Retention |

Crashlytics is enabled with default reporting in release builds; debug builds set `setCrashlyticsCollectionEnabled(false)`.

---

## 13. Internationalization

- **MK** (default for `mk-*` locales) and **EN** (fallback).
- All user-facing strings live in `strings.xml`; no hardcoded text in Composables.
- Master string table is mirrored under `shared/strings/` for the future iOS port — single source for translation work.
- Date/number formatting uses `androidx.core.os.LocaleListCompat`.
- Job postings are user-generated and posted in whatever language the employer chooses; we don't auto-translate in v1.

---

## 14. Compliance & privacy

- **Region:** `eur3` (europe-west) for Firestore, Storage, Functions.
- **Consent:** First-launch screen presents Privacy Policy + Terms; consent timestamp persisted on `users/{uid}.consents`.
- **Data export:** Self-service from Settings → "Download my data" → callable function returns a JSON archive in Cloud Storage with a signed 24h URL.
- **Account deletion:** Settings → "Delete account" → `deleteAccount` callable cascades:
  - Auth user removed
  - User docs and subcollections deleted
  - Storage objects under `users/{uid}/` deleted
  - Owned postings → `status: "removed"` (kept for application audit trail)
  - Applications kept but seeker name replaced with "Deleted user"
  - Messages kept; `senderUid` redacted to a tombstone value
- **Retention:** Inactive expired postings purged after 12 months. Messages kept indefinitely unless either party deletes their account.
- **Logging:** Cloud Functions log only event metadata, never message bodies or CV content.

---

## 15. Performance & cost guardrails

- Postings feed paginated 20 per page; image thumbnails resized via Storage extension or pre-uploaded sized variants.
- Thread message pagination 30 per page, newest first.
- Firestore reads minimised by:
  - Denormalised company name/logo on each posting doc
  - Profile snapshot embedded on each application doc (avoids reads when listing applications)
  - Unread counts maintained on thread doc
- Cloud Storage uploads enforce content-type and 5 MB per-file limit at rule level.
- App Check protects against Functions abuse.
- Budget alerts set at €20, €50, €100 per month in GCP billing.

---

## 16. Roadmap

### v1.0 (MVP)
Everything in §1.1.

### v1.1 (post-MVP)
- Web admin panel (Firebase Hosting + small Next.js)
- Bulk reject / bulk message in employer inbox
- Posting templates

### v2.0
- iOS client (SwiftUI, same Firebase backend)
- Multi-recruiter per company
- Algolia/Typesense full-text search
- Custom screening questions per job

### v2.x
- Featured/promoted postings (paid)
- Interview scheduling integrated with Calendar

---

## 17. Open questions / decisions to revisit

1. **Verification blocklist** for free-mailbox domains — start with the standard set, review monthly.
2. **Should companies be allowed to be public-mailbox-domain (`@gmail.com`) employers** with manual admin verification? Default: yes, with a "pending verification" badge on their postings.
3. **CV PDF size limit** — 5 MB seems plenty for v1; revisit if seekers complain.
4. **Image compression** — use the official "Resize Images" Firebase Extension on uploads to `/companies/*/logo.*` and on profile photos.
5. **Anonymous applications** — not in v1; revisit based on demand.
6. **New-thread daily quota** — set at 5/user/day in v1 via Remote Config. Revisit after early launch metrics — too low and good employers get frustrated, too high and bots win.
7. **Eligibility for thread initiation** — currently requires verified company (employer side) and 60% profile completeness (seeker side). Revisit thresholds once we see actual user behaviour.
8. **Read receipts visibility** — currently always on for both parties. Some users may want to disable; defer to v1.1 unless feedback demands it sooner.
9. **Cold-outreach by employers** — option B unlocks employer→seeker DMs, but v1 has no employer-side seeker browsing UI. The path in v1 is therefore: (a) seeker applies → employer can message back, or (b) employer somehow obtains a profile deep-link. Decide for v1.x whether to add an employer-side "Browse seekers" feature.
10. **Seeker self-protection from unwanted employer outreach** — v1 gives seekers `mute` (silence notifications) and `archive` (hide from inbox), but no way to stop messages entirely. If unwanted outreach becomes a real problem, consider adding a seeker-side "report user" → admin block in v1.1.

---

## 18. Acceptance criteria for v1.0

- A seeker can sign up, complete a profile, search and apply to a posting, and receive a push when the employer replies — all on a fresh Android install in under 5 minutes.
- An employer can sign up, verify by domain, publish a posting, receive an application, change its status, and message the seeker — in under 5 minutes.
- Firestore rules pass the test suite in `firebase/functions/test/rules.test.ts` (covering the scenarios in [SECURITY_RULES.md](./SECURITY_RULES.md)).
- Crashlytics free-of-fatals rate ≥ 99.5% over the first 7 days post-launch.
- App size under 25 MB (release APK).
- Cold-start time under 2.5 s on a mid-range 2022 Android device.
