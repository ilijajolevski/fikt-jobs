# API contracts — Cloud Functions

Functions live in `firebase/functions/src/` (TypeScript, Node 20). All callables enforce **App Check** and `auth != null`. Triggers run with admin privileges.

## Callables

### `signUpEmployer`

```
request: {
  email: string,
  password: string,
  fullName: string,
  position: string,
  companyName: string,
  companyWebsite?: string,
  companyDescription: string,
  companyIndustry?: string,
  companySize?: string
}

response: {
  uid: string,
  companyId: string,
  verified: boolean
}

errors:
  - already-exists       (email already registered)
  - invalid-argument     (missing fields, weak password)
  - failed-precondition  (App Check missing)
```

Sets custom claims `role: "employer"`, `companyId: <new id>`, `verified: false`. Triggers email verification.

### `deleteAccount`

```
request: { confirmation: "DELETE" }
response: { ok: true }
```

Cascades:
1. Delete `users/{uid}` and all subcollections.
2. Delete Storage objects under `users/{uid}/`.
3. If employer: mark all their `postings` as `status: "removed"`; mark `companies/{cid}.ownerUid` to `null` (orphaned, admin recovers manually).
4. Anonymise this user's display name in all `applications` and `threads` they appear in to `"Deleted user"`.
5. Delete the Firebase Auth user.

### `requestDataExport`

```
request: {}
response: { downloadUrl: string, expiresAt: Timestamp }
```

Builds a JSON archive of the caller's data, places it at `gs://.../exports/{uid}/{timestamp}.json`, returns a 24h signed URL.

### `startThread`

```
request: {
  recipientUid: string,
  context?: {
    kind: "posting" | "application" | "profile",
    id: string
  }
}

response: {
  threadId: string,
  alreadyExisted: boolean
}

errors:
  - failed-precondition  (App Check missing, eligibility unmet)
  - permission-denied    (caller blocked or recipient blocked the caller)
  - resource-exhausted   (daily new-thread quota exceeded)
  - not-found            (recipient does not exist or is deactivated)
```

Validates atomically:
1. Caller is signed in and their account is `active`.
2. Recipient exists and is `active`.
3. The pair has at least one verified side (verified company OR seeker with profile completeness ≥ 60%).
4. No employer block exists for this (employer, seeker) pair: `blocks/{employerUid}_{seekerUid}` is absent. (If the seeker is the caller and they're trying to message an employer who has blocked them, this check rejects.)
5. Caller has not exceeded the daily new-thread quota (default 5/day, set in Remote Config).

If `threads/{sortedUids.join("_")}` already exists, returns it with `alreadyExisted: true`. Otherwise creates it with denormalised display fields and the optional `initialContextRef`, then returns the new id.

## Firestore triggers

### `onApplicationCreate` — `applications/{id}` `onCreate`

```ts
- increment postings/{postingId}.applicationCount by 1
- create users/{employerUid}/notifications/{auto} (type: application_new)
- send FCM to employer's tokens
- log analytics event application_submitted
```

### `onApplicationStatusUpdate` — `applications/{id}` `onUpdate`

```ts
if (before.status != after.status):
  - create users/{seekerUid}/notifications/{auto} (type: application_status)
  - send FCM to seeker's tokens
```

### `onMessageCreate` — `threads/{tid}/messages/{mid}` `onCreate`

```ts
- update threads/{tid}: lastMessage*, lastMessageSenderUid, unreadCount[recipient]++
- if archivedBy[recipient] is true:
    clear archivedBy[recipient]      // auto-unarchive on new message
- if recipient.notificationPrefs.messages == true
  AND threads/{tid}.mutedBy[recipient] != true:
    - create users/{recipientUid}/notifications/{auto} (type: message)
    - send FCM to recipient
- (note) the thread is always pre-created by the startThread callable;
  this trigger no longer creates threads lazily
```

### `onPostingCreate` — `postings/{id}` `onCreate`

```ts
- compute searchableTokens (lowercased keyword tokens) and write back
- query users where notificationPrefs.alerts == true
  AND any of their savedSearches match this posting
  → enqueue alert notifications + FCM
```

### `onCompanyUpdate` — `companies/{id}` `onUpdate`

```ts
if (name or logoUrl changed AND status active):
  - fan out to all postings of this company where status == 'active'
    updating denormalised companyName/companyLogoUrl
```

### `onUserAuthDelete` — Firebase Auth `onDelete`

Belt-and-braces: if `deleteAccount` was bypassed, run a minimal cleanup of `users/{uid}` and tokens.

## Scheduled jobs

### `expirePostings` — every 1 h

```ts
batch update postings where status == 'active' AND activeUntil < now
  → status: 'expired'
```

### `pruneStaleFcmTokens` — daily at 03:00

```ts
delete users/*/fcmTokens/* where lastSeen < now - 60d
```

### `purgeExpiredPostings` — weekly

```ts
delete postings where status == 'expired' AND activeUntil < now - 365d
  AND applicationCount == 0
```

## Conventions

- All Functions use the **Functions v2 API** (`onCall`, `onDocumentCreated`, etc.).
- Region: `europe-west1`.
- Idempotency: all triggers tolerate at-least-once delivery. Counter increments use Firestore transactions where exactness matters; for application-counter we accept eventual consistency.
- Errors logged to Cloud Logging with the user's uid (never their email or message body).
