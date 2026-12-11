# AGENTS.md

Concise engineering guardrails for AI coding agents working in **Gym Membership Check-In**.
Consult `docs/architecture.md` and `docs/adr/` (`001`–`005`) for background rationale rather than guessing or duplicating spec prose.

## 1. Architecture & Layer Boundaries

- **`:shared` (`commonMain`, `commonTest`, `androidMain`, `iosMain`) — Single Source of Truth (ADR-004, ADR-005):**
  - Owns domain models (`Member`, `MembershipStatus`), tariff plans (`1, 3, 6, 12` months), inclusive expiration rules (`today <= endsOnInclusive`, month-end clamping via `kotlinx-datetime`), name validation (`MemberValidation`), and `MemberIdGenerator` (6-char Crockford Base32 `XXX-XXX` with tolerant lookup/normalization).
  - Keep pure domain logic and date/ID rules in `commonMain`; isolate platform UUID/actuals in `androidMain` and `iosMain`.
  - Add or update unit tests in `:shared/src/commonTest` whenever changing domain models, date math, status rules, or ID generation/normalization.
- **`:app` (Android — Jetpack Compose + Room):**
  - Consumes `:shared` (`project(":shared")`).
  - Keep UI in Compose and local persistence in Room (`DefaultGymRepository`).
- **`ios/` (iOS — SwiftUI + SharedDomain.xcframework):**
  - Links `SharedDomain.xcframework` built from `:shared`.
  - Keep SwiftUI views and `AVFoundation` / `Vision` / `CoreImage` / `FileManager` (`members.json`, `photos/<id>.jpg`) in `ios/`, delegating business calculations, validation, and ID rules to `SharedDomain`.

## 2. Non-Negotiable Constraints

- **Offline & Single-Device by Default (ADR-001):** Do not add backend APIs, cloud sync, user accounts/auth, or multi-device sync unless explicitly requested for a task.
- **Minimal QR Payload (ADR-002, ADR-005):** QR codes encode only the normalized `XXX-XXX` member ID. Do not embed personal data or extra fields into the QR payload.
- **Scoped Changes Only:** Edit only files relevant to the task. Do not refactor unrelated screens, rename established contracts, or introduce new dependencies without clear need.
- **No Secrets:** Never commit API keys, signing keystores, local `.env` values, or sample member photos/data.

## 3. Build & Verification Commands

Run relevant checks after changes before finishing:

- **Android & Shared Gradle build/tests:** `./gradlew :shared:testDebugUnitTest :app:assembleDebug` (or `./gradlew assembleDebug`)
- **iOS XCFramework:** `./gradlew :shared:assembleSharedDomainReleaseXCFramework`
- **iOS Simulator build/tests (macOS):**
  `xcodebuild -project ios/GymCheckIn.xcodeproj -scheme GymCheckIn -sdk iphonesimulator -configuration Debug build CODE_SIGNING_ALLOWED=NO`

## 4. Workflow

1. Read only the relevant ADRs/docs and target files for the current task to keep context lean.
2. Put shared business logic in `:shared` (`commonMain` + `commonTest`) rather than duplicating rules in `:app` and `ios/`.
3. Verify compilation and tests for affected targets before concluding, and report exact commands run and any untested platform targets (e.g. when running without Xcode or Android emulator).