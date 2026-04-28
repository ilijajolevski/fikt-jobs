# Security Rules — design notes

This document is the source of truth for **why** rules look the way they do. The rules themselves live in `firebase/firestore.rules` and `firebase/storage.rules` and are exercised by the test suite in `firebase/functions/test/rules.test.ts`.

## Identity & claims

Every authenticated request carries an ID token with custom claims:

| Claim | Set by | Values |
|---|---|---|
| `role` | `signUpEmployer` callable, default `"seeker"` for self-signup | `seeker` / `employer` / `admin` |
| `companyId` | `signUpEmployer` (employer-only) | string |
| `verified` | `onCompanyVerification` | boolean |

Helpers used in rules:

```
function signedIn() { return request.auth != null; }
function uid()       { return request.auth.uid; }
function role()      { return request.auth.token.role; }
function isSeeker()   { return role() == 'seeker'; }
function isEmployer() { return role() == 'employer'; }
function isAdmin()    { return role() == 'admin'; }
function companyId() { return request.auth.token.companyId; }
```

## Per-collection summary

### users/{uid}
- read: self OR (target.role == 'seeker' AND target.seekerProfile.isPublic AND requester is employer who has received an application from this seeker)
- write: self only; `role` field cannot be changed client-side
- delete: only via `deleteAccount` callable

### users/{uid}/seekerProfile/data
- read: same as parent user doc
- write: self (must be seeker)

### users/{uid}/employerProfile/data
- read: self only
- write: self (must be employer)

### users/{uid}/savedSearches/{searchId}
- read/write: self only

### users/{uid}/notifications/{nid}
- read/update: self (only `read` flag updatable)
- create/delete: server only (Cloud Functions)

### users/{uid}/fcmTokens/{tid}
- read/write: self only

### companies/{cid}
- read: any signed-in user
- create: only via `signUpEmployer` callable (rule denies direct creates)
- update: `ownerUid == uid()` AND immutable: `id`, `ownerUid`, `verified`
- delete: admin only

### postings/{pid}
- read: any signed-in user when `status == 'active'`; full read for the posting's `ownerUid`
- create: employer with `companyId == companyId()`, `ownerUid == uid()`, `companyVerified` enforced from server-side state, `status == 'active'`, `postedAt == now`, `activeUntil` within 1–90 days
- update: `ownerUid` only; cannot mutate `companyId`, `ownerUid`, `postedAt`, `applicationCount`
- delete: only via Cloud Function (status flips to `removed` instead)

### applications/{aid}
- create: seeker only; id must equal `{postingId}_{uid()}`; posting must be active (cross-doc `get()` check); fields `status='new'`, `submittedAt==now`, `seekerUid==uid()`, `employerUid` must match the posting's `ownerUid`
- read: `seekerUid == uid()` OR `employerUid == uid()`
- update: 
  - seeker can change status only `new|reviewing → withdrawn`
  - employer can change status to `reviewing|shortlisted|rejected|hired`
  - all other fields immutable
- delete: server only

### threads/{tid}
- read: `uid() in resource.data.participantUids`
- create: **only via `startThread` Cloud Function** (server admin SDK bypasses rules); the rule denies all client `create`
- update by client: limited to:
  1. recipient zeroing their own `unreadCount[uid()]`
  2. participant toggling their own `mutedBy[uid()]`
  3. **seeker only** toggling their own `archivedBy[uid()]` (employer cannot write to `archivedBy` in v1)
  All other fields immutable from client; `lastMessage*` and auto-clear of `archivedBy[recipient]` on new message are written only by the `onMessageCreate` trigger.
- delete: server only

### threads/{tid}/messages/{mid}
- create:
  - signed in, App Check valid
  - `senderUid == uid()`
  - `uid() in parent.participantUids`
  - **no employer block exists** for this (employer, seeker) pair: `!exists(/blocks/{employerUid}_{seekerUid})`
  - `text.size() in 1..2000`
  - both participant accounts are `status: "active"`
- read: `uid() in parent.participantUids`
- update: only the *recipient* (i.e. `senderUid != uid()`) can flip `read` from false → true; nothing else
- delete: disabled

### blocks/{bid}
- create: caller is an employer (`role() == "employer"`); `uid() == request.resource.data.employerUid`; id == `{uid()}_{seekerUid}`
- delete: same employer
- read: only the `employerUid` and `seekerUid` of the block

## Cloud Storage rules

```
/users/{uid}/cv.pdf
  - write: own; size < 5MB; contentType == 'application/pdf'
  - read:  own
           OR (employer who has any application from this seeker — checked via Firestore exists())

/users/{uid}/avatar.{jpg|png|webp}
  - write: own; size < 2MB; image/* contentType
  - read:  any signed-in user

/companies/{cid}/logo.{jpg|png|webp}
  - write: company.ownerUid == uid; size < 2MB; image/*
  - read:  public (no auth required — needed for unauth web previews if added later; in practice Android client is always authed)

/applications/{aid}/extra.{ext}
  - write: only when application doc is being created and uid matches the seeker; size < 5MB
  - read:  application's seekerUid OR employerUid
```

## Test scenarios (must pass)

1. ✅ Seeker can create their own profile, cannot read another seeker's private profile.
2. ✅ Employer cannot read a seeker's private profile but CAN once an application from that seeker exists.
3. ✅ Employer cannot create a posting for a different `companyId`.
4. ✅ Seeker cannot apply twice (deterministic id collision).
5. ✅ Seeker cannot apply to an inactive/expired posting.
6. ✅ Seeker cannot set their own application status to `hired`.
7. ✅ Employer cannot set application status to `withdrawn`.
8. ✅ When an employer block exists, the seeker cannot send messages and the employer cannot send messages either (block is bidirectional in effect even though only the employer can issue it).
9. ✅ Seeker attempting to write to `blocks/*` is denied (only employers may block).
10. ✅ Non-participant cannot read messages from a thread.
11. ✅ Anyone signed in can read active postings; expired postings are hidden unless owner.
12. ✅ Recipient can mark their unread messages read; sender cannot mark their own as read.
13. ✅ Direct write to `companies` (bypassing the callable) is denied.
14. ✅ Direct client `create` to `threads/{tid}` is denied — even by a participant.
15. ✅ Participant can decrement their own `unreadCount[uid]` to 0 but cannot edit the other's.
16. ✅ Either participant can toggle their own `mutedBy[uid]` but cannot toggle the other's.
17. ✅ Seeker can toggle their own `archivedBy[uid]`; employer cannot toggle `archivedBy` for any uid.
18. ✅ When an archived thread receives a new message, the trigger clears `archivedBy[recipient]` (verified via Functions test, not rules).
19. ✅ Read access to `blocks/{bid}` is limited to the employer and the seeker; third parties get permission-denied.
20. ✅ After the employer deletes the block, messaging resumes immediately.
