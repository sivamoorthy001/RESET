# RESET Android Offline APK Conversion Brief

## Source
Repository: https://github.com/sivamoorthy001/RESET
Original source archive expected at repository root: `reset-app-main.zip`.

## Objective
Convert the existing RESET application into a complete, installable Android APK that works fully offline. This is a port of the existing app, not a redesign or a new habit tracker. Preserve the original visual identity, UI, content, rules, and functionality as closely as possible.

Before implementation, inspect the entire source archive and codebase: frontend, Express backend, SQLite schema, API routes, assets, lessons, cards, templates, translations, and tests. Produce a feature inventory and dependency map.

## Requirements

### Android and offline operation
- Deliver a standalone Android APK; no laptop, Node server, remote backend, internet connection, cloud account, paid service, or subscription may be required for core use.
- Choose a maintainable Android architecture. A Capacitor app with a maintained native SQLite integration or a native Android implementation is acceptable. Do not merely wrap the website while leaving server dependencies in place.
- Bundle all essential assets and content.
- Implement Android lifecycle/back-button behaviour, responsive layouts, app icon, splash screen, status/navigation styling, and appropriate permissions.

### Local data
Replace server APIs and sessions with a robust local Android data layer backed by SQLite. Store profiles/local accounts, settings, habits, categories, daily completions, skips, streaks, history, XP, levels, mastery, coins, rewards, purchases, achievements, quests, weekly boss progress, cards, lessons and lesson completion, seasons/local progression, statistics, and reminder settings.
Use transactions, validation, migrations, and error handling. Data must survive app and phone restarts and app updates where schema compatibility permits. Never store passwords in plaintext. Add local JSON backup/restore if practical.

### Preserve original features
Audit and preserve the original implementation of:
1. Habit creation, editing, completion, archiving and difficulty.
2. Categories, daily tracking and the 66-day challenge.
3. Streaks, skipped days, heatmaps and insights.
4. XP, levels and mastery.
5. Daily quests and weekly boss challenges.
6. Coins, rewards shop, purchases, card packs and collections.
7. Achievements, seasons and progression.
8. Lessons, guided breathing and onboarding/starter habits.
9. Reminders/notifications, statistics, export and account management.

Reuse original business rules and calculations. Do not use mock data or placeholder buttons. Implement meaningful local equivalents for server-dependent features. Global multiplayer rankings and genuinely server-wide features cannot remain globally synchronized offline; document limitations and offer local alternatives where sensible.

### English only
Make English the only language. Remove Spanish language selection and ensure every screen, dialog, notification, error, lesson and onboarding flow is English. Search for and fix untranslated Spanish strings.

### Remove network requirements
Remove Express/server API dependencies, remote sessions, cloud database, online authentication and push notification dependencies from normal operation. No essential screen or action may fail in airplane mode. Use Android local notifications instead of push notifications.

### Testing and delivery
- Run original tests where possible; add Android/database tests.
- Build the APK and fix compilation/runtime errors.
- Test install and launch, onboarding, local account flow, CRUD and completion of habits, streaks, XP/levels, rewards, lessons, breathing, reminders, persistence after restart, and airplane-mode operation.
- Verify there is no Spanish UI text and no core server dependency.
- Do not claim a feature or test passed unless it was actually verified.
- Preserve the original source archive and original project.
- Develop on branch `android-offline-port`; do not overwrite `main`.
- Add build/installation documentation and GitHub Actions for APK builds.
- Provide the APK as a GitHub Actions artifact or GitHub Release. A debug APK is acceptable for initial testing; document release signing.

## Required workflow
1. Inspect and extract the complete source archive.
2. Inventory features, routes, data models and server dependencies.
3. Design the Android architecture and SQLite schema/migrations.
4. Port UI and business logic, replacing server calls with local operations.
5. Implement Android notifications and platform integration.
6. Build, test, fix, and verify offline operation.
7. Commit the complete source on `android-offline-port` and open a PR against `main`.

## Final acceptance criteria
Deliver a complete Android project, installable APK, persistent local SQLite database, English-only UI, preserved RESET design and core behaviour, offline operation, successful build/test evidence, installation instructions, and an honest list of any unavoidable feature limitations. Do not stop at a plan or scaffold: implement and verify the application.
