# FIKT-Jobs

A mobile job board platform connecting job seekers with employers, built on Firebase. Initial release targets **Android** (Kotlin + Jetpack Compose); **iOS** is planned for a future milestone.

> Repository: https://github.com/ilijajolevski/fikt-jobs

---

## Repository structure

This is a **monorepo** containing all platform projects. Each top-level folder is an independent project that can be opened, built, and versioned on its own.

```
fikt-jobs/
├── README.md                  # This file
├── LICENSE
├── .gitignore
├── .editorconfig
├── docs/                      # Cross-project documentation
│   ├── SPECIFICATION.md       # Product & technical specification (canonical)
│   ├── DATA_MODEL.md          # Firestore data model reference
│   ├── SECURITY_RULES.md      # Rules-design notes & test scenarios
│   ├── API_CONTRACTS.md       # Cloud Functions contracts (callable + triggers)
│   ├── ANALYTICS.md           # Tracked events and funnels
│   ├── RELEASE_NOTES.md       # Per-version changelog
│   └── diagrams/              # Mermaid sources kept here for reuse
│       ├── architecture.mmd
│       ├── auth_flow.mmd
│       ├── data_model.mmd
│       ├── apply_flow.mmd
│       └── messaging_flow.mmd
│
├── android/                   # Android app (Kotlin, Jetpack Compose, Material 3)
│   ├── app/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── gradle/
│   └── README.md              # Android-specific build/run instructions
│
├── ios/                       # iOS app — placeholder, to be implemented
│   └── README.md              # "Coming in v2" notice + planned tech (SwiftUI)
│
├── firebase/                  # Everything Firebase-side, version-controlled
│   ├── firestore.rules
│   ├── firestore.indexes.json
│   ├── storage.rules
│   ├── firebase.json
│   ├── .firebaserc
│   ├── functions/             # Cloud Functions (TypeScript, Node 20)
│   │   ├── src/
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── emulator/              # Seed data & emulator config
│   └── README.md
│
├── design/                    # UX assets — Figma exports, mockups, icon sources
│   ├── mockups/
│   ├── icons/
│   └── README.md
│
├── shared/                    # Cross-platform assets (logos, brand strings, i18n master)
│   ├── strings/               # MK + EN master string tables
│   ├── brand/
│   └── README.md
│
└── tools/                     # One-off scripts (data migration, seed loaders, etc.)
    └── README.md
```

### Why a monorepo?

- Single source of truth for **Firestore rules**, **indexes**, and **Cloud Functions** — both the Android client and the future iOS client must respect the same contract.
- The `shared/` folder holds bilingual strings and brand assets so the Android and iOS apps don't drift apart on copy or visuals.
- Documentation in `docs/` describes the platform once, not per-client.
- A single GitHub Actions workflow can lint rules, run Functions tests, and build the Android app in one CI pass.

### Branching

- `main` — protected, always releasable.
- `develop` — integration branch.
- `feat/<short-name>` — feature branches off `develop`.
- `fix/<short-name>` — bug fixes.
- Tags follow `android-vX.Y.Z`, `ios-vX.Y.Z`, `functions-vX.Y.Z` for per-project releases.

---

## Quick start

### Prerequisites

- **Android Studio** (latest stable), JDK 17, Android SDK 34+
- **Node.js 20.x** for Cloud Functions and Firebase CLI
- **Firebase CLI**: `npm install -g firebase-tools`
- A Firebase project (for development you can use the **emulator suite** without one)

### Clone and bootstrap

```bash
git clone https://github.com/ilijajolevski/fikt-jobs.git
cd fikt-jobs

# Firebase side
cd firebase
npm --prefix functions install
firebase emulators:start         # Auth, Firestore, Storage, Functions

# Android side (in a second terminal)
cd ../android
# Open in Android Studio and run on an emulator/device
# google-services.json goes into android/app/ — see android/README.md
```

The Android app is wired to talk to the local emulator suite when built in `debug` mode (toggle in `gradle.properties`).

---

## Documentation index

| Document | Purpose |
|---|---|
| [docs/SPECIFICATION.md](./docs/SPECIFICATION.md) | Full product + technical spec — start here |
| [docs/DATA_MODEL.md](./docs/DATA_MODEL.md) | Firestore collections, fields, and relationships |
| [docs/SECURITY_RULES.md](./docs/SECURITY_RULES.md) | Security model and test scenarios |
| [docs/API_CONTRACTS.md](./docs/API_CONTRACTS.md) | Cloud Functions (callable + triggers) |
| [docs/ANALYTICS.md](./docs/ANALYTICS.md) | Analytics events and conversion funnels |
| [android/README.md](./android/README.md) | Android-specific build & architecture notes |
| [firebase/README.md](./firebase/README.md) | Firebase project setup & Functions deployment |

---

## Tech stack at a glance

| Layer | Choice |
|---|---|
| Backend | **Firebase only** — Auth, Firestore, Cloud Storage, Cloud Functions, FCM, Analytics, Crashlytics, Remote Config, App Check |
| Region | `eur3` (europe-west) |
| Android language | Kotlin |
| Android UI | Jetpack Compose + Material 3 |
| Android architecture | MVVM + Clean Architecture (data / domain / ui) |
| Android DI | Hilt |
| Android async | Coroutines + Flow |
| Android navigation | Navigation Compose |
| Functions runtime | Node.js 20, TypeScript |
| iOS (future) | Swift, SwiftUI |

---

## Maintainers

- **Ilija Jolevski** — project lead, FIKT / UKLO

## License

TBD — add a `LICENSE` file before first public release. Recommended: MIT or Apache-2.0.
