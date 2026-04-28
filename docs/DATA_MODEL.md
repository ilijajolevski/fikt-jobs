# Data Model

Authoritative reference for Firestore collections and document shapes. All fields are camelCase. Timestamps are Firestore `Timestamp`.

## Collection map

```
/users/{uid}
    /seekerProfile/data
    /employerProfile/data
    /savedSearches/{searchId}
    /notifications/{notificationId}
    /fcmTokens/{tokenId}

/companies/{companyId}

/postings/{postingId}

/applications/{applicationId}        # id = "{postingId}_{seekerUid}"

/threads/{threadId}                  # id = sortedUids.join("_")
    /messages/{messageId}

/blocks/{blockId}                    # id = "{employerUid}_{seekerUid}"
```

---

## Documents

### users/{uid}

```ts
{
  uid: string,
  email: string,
  emailVerified: boolean,
  role: "seeker" | "employer" | "admin",
  displayName: string,
  photoUrl?: string,
  locale: "mk" | "en",
  notificationPrefs: {
    messages: boolean,
    applications: boolean,
    alerts: boolean
  },
  consents: {
    termsAcceptedAt: Timestamp,
    privacyAcceptedAt: Timestamp
  },
  status: "active" | "deactivated",
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

### users/{uid}/seekerProfile/data

```ts
{
  headline: string,             // "CS student, looking for backend internship"
  bio: string,                  // free text, max 1000 chars
  education: [{
    institution: string,
    degree: string,
    field: string,
    startYear: number,
    endYear?: number,
    current: boolean
  }],
  experience: [{
    company: string,
    role: string,
    startDate: Timestamp,
    endDate?: Timestamp,
    current: boolean,
    description: string
  }],
  skills: string[],
  languages: [{
    name: string,
    level: "basic" | "intermediate" | "fluent" | "native"
  }],
  links: { linkedin?: string, github?: string, portfolio?: string },
  cvUrl?: string,               // Cloud Storage path
  cvUploadedAt?: Timestamp,
  isPublic: boolean,
  completenessPercent: number,  // computed client-side, written for indexes
  updatedAt: Timestamp
}
```

### users/{uid}/employerProfile/data

```ts
{
  companyId: string,
  fullName: string,
  position: string,
  phone?: string,
  updatedAt: Timestamp
}
```

### users/{uid}/savedSearches/{searchId}

```ts
{
  id: string,
  ownerUid: string,
  name: string,
  keyword?: string,
  locations?: string[],
  employmentTypes?: ("full" | "part" | "intern" | "contract")[],
  workModes?: ("onsite" | "remote" | "hybrid")[],
  alertsEnabled: boolean,
  createdAt: Timestamp
}
```

### users/{uid}/notifications/{notificationId}

```ts
{
  id: string,
  type: "message" | "application_new" | "application_status" | "alert" | "system",
  title: string,
  body: string,
  data: { [key: string]: string },   // deep-link payload
  read: boolean,
  createdAt: Timestamp
}
```

### users/{uid}/fcmTokens/{tokenId}

```ts
{
  token: string,
  platform: "android" | "ios",
  lastSeen: Timestamp
}
```

### companies/{companyId}

```ts
{
  id: string,
  name: string,
  logoUrl?: string,
  website?: string,
  description: string,
  industry?: string,
  size?: "1-10" | "11-50" | "51-200" | "201-1000" | "1000+",
  ownerUid: string,
  pendingDomain?: string,           // set on signup, cleared on verification
  verified: boolean,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

### postings/{postingId}

```ts
{
  id: string,
  companyId: string,
  ownerUid: string,
  // denormalised from company for cheap reads in lists
  companyName: string,
  companyLogoUrl?: string,
  companyVerified: boolean,

  title: string,
  description: string,
  requirements: string,
  location: string,                  // "Bitola, MK" or "Remote"
  workMode: "onsite" | "remote" | "hybrid",
  employmentType: "full" | "part" | "intern" | "contract",
  salaryRange?: string,              // free-text v1, e.g. "30 000 – 45 000 MKD/mo"

  postedAt: Timestamp,
  activeUntil: Timestamp,
  status: "active" | "expired" | "closed" | "removed",

  applicationCount: number,          // maintained by Cloud Function
  flaggedCount: number,              // for moderation
  searchableTokens: string[]         // lowercased keyword tokens, for v1 prefix-match search

  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

### applications/{applicationId}

> `applicationId = "{postingId}_{seekerUid}"` — deterministic to prevent duplicates.

```ts
{
  id: string,
  postingId: string,
  postingTitle: string,              // denormalised
  companyId: string,
  companyName: string,
  employerUid: string,
  seekerUid: string,
  seekerName: string,                // denormalised; redacted on account delete

  coverLetter?: string,
  cvUrl?: string,
  extraFileUrl?: string,

  // immutable snapshot of seekerProfile at apply-time so historic applications
  // don't change when the seeker edits their profile
  profileSnapshot: { /* same shape as seekerProfile */ },

  status: "new" | "reviewing" | "shortlisted" | "rejected" | "hired" | "withdrawn",
  statusUpdatedAt: Timestamp,
  submittedAt: Timestamp
}
```

### threads/{threadId}

> `threadId = sortedUids.join("_")` — deterministic, prevents duplicate threads between the same two users. Threads are between two users and are independent of any application; they may carry an *optional* application/posting context that the initiator chose to bring up.

```ts
{
  id: string,
  participantUids: [uidA, uidB],         // sorted; used for array-contains queries
  seekerUid: string,
  seekerName: string,
  seekerPhotoUrl?: string,
  employerUid: string,
  employerName: string,
  companyId: string,
  companyName: string,
  companyLogoUrl?: string,

  // optional context the thread was started from
  initialContextRef?: {
    kind: "posting" | "application" | "profile",
    id: string,
    label: string                        // denormalised display label
  },

  lastMessageText: string,
  lastMessageSenderUid: string,
  lastMessageAt: Timestamp,
  unreadCount: { [uid: string]: number },
  mutedBy: { [uid: string]: boolean },   // per-user mute toggle (any participant)
  archivedBy: { [uid: string]: boolean }, // hide-from-inbox toggle; only seekerUid may write in v1; auto-cleared on new message

  createdAt: Timestamp,
  createdByUid: string                   // who initiated the thread
}
```

### threads/{threadId}/messages/{messageId}

```ts
{
  id: string,
  senderUid: string,
  text: string,                          // max 2000 chars
  // optional inline reference card rendered in the message bubble
  contextRef?: {
    kind: "posting" | "application",
    id: string,
    label: string
  },
  read: boolean,
  createdAt: Timestamp
}
```

### blocks/{blockId}

> `blockId = "{employerUid}_{seekerUid}"` — only employers can block. A block prevents messaging in either direction between this employer and seeker, across all threads they share.

```ts
{
  id: string,
  employerUid: string,
  seekerUid: string,
  reason?: string,
  createdAt: Timestamp
}
```

---

## Denormalisation rationale

Firestore reads are billed per document. To keep list views cheap:

- **postings** carry `companyName`, `companyLogoUrl`, `companyVerified` so the feed does not fetch each company doc.
- **applications** carry `postingTitle`, `companyName`, `seekerName` so the employer's inbox does not join.
- **threads** carry both parties' display names and the company's brand so the threads list renders from a single query.

When a company changes its name or logo, a Cloud Function fans out the change to active postings and open threads. Stale denormalised values on closed postings/threads are intentional — they reflect the state at the time of the interaction.
