# On Deck - macOS Menu Bar and Windows Tray App

## What This Is
A native macOS menu bar app that monitors live MLB games and alerts when your fantasy baseball players (from Fantrax) are batting or pitching. `windows/` holds a feature-parity Windows port (.NET 10, WPF).

## Tech Stack (macOS)
- Swift 6 / SwiftUI
- macOS 26+ deployment target
- No third-party dependencies

## Build and deploy rules
- Build and run the tests to check your changes. If this machine can't build the platform you changed (the Mac app needs macOS), say it wasn't checked.
- Don't deploy or install either app - Brian does that. On the Mac, deploying replaces the running copy in `/Applications`.

## Windows app
Run from the repo root; a bare `dotnet test` there finds no project:

```bash
dotnet build windows/OnDeck.slnx
dotnet test windows/OnDeck.slnx
```

- Quit a running `onDeck.exe` first. It locks `OnDeck.Core.dll`, so the App tests fail to build while the Core tests still print `Passed!`. A good run prints `Passed!` twice, once per test project.
- The Swift code is the spec: `OnDeck.Core` mirrors its names, so check whether a logic change on one side is needed on the other.
- `OnDeck.Core` runs on one logical thread and has no Windows dependencies. Don't add `ConfigureAwait(false)` there.
- Read `windows/HANDOFF.md` before larger changes, and `windows/ACRYLIC-OPEN-ISSUE.md` before touching the flyout or panel backdrop.

## Build (macOS)
CLI builds use `-derivedDataPath build` so output lands at a known repo-local
path (`./build/`, gitignored). This avoids depending on Xcode's global
DerivedData (`~/Library/Developer/Xcode/DerivedData/onDeck-*`), which can
contain multiple stale entries keyed off project-path hashes - that bit us
once with deploys silently picking up stale binaries.

```bash
xcodebuild -scheme onDeck -destination 'platform=macOS' -derivedDataPath build build
```

## Run (macOS)
Open `onDeck.xcodeproj` in Xcode and Run (Cmd+R), or:
```bash
xcodebuild -scheme onDeck -destination 'platform=macOS' -derivedDataPath build build && open build/Build/Products/Debug/onDeck.app
```

## Clean (macOS)
```bash
rm -rf build
```

## Deploy (macOS, Brian only)
```bash
xcodebuild -scheme onDeck -configuration Release -destination 'platform=macOS' -derivedDataPath build build && \
  pkill -x onDeck; sleep 1; \
  rm -rf /Applications/onDeck.app && \
  cp -R build/Build/Products/Release/onDeck.app /Applications/ && \
  open /Applications/onDeck.app
```

## Key Patterns
- `@Observable` classes for state management
- Swift concurrency (async/await) for networking
- Centralized REST polling: single coordinator polls every 10s using `/diffPatch` for cached games (2 bytes when idle), falls back to full `/feed/live` on errors or during game phase transitions
- Schedule endpoint uses `hydrate=lineups` - returns batting orders as soon as managers submit lineup cards (often hours pre-game)
- Pre-game one-shot polls at 2h/1h/30m milestones for lineup data; coordinator sleeps directly to next event time (no polling loops)
- UserDefaults for persistence (roster cache, settings)
- Done section filters by `statLine` - only shows players with stats matching their role (pitching for pitcher-only, batting for hitters)

## Gotchas
- App entitlements: sandboxed + network client (`onDeck.entitlements`) - relevant if network calls fail
- Daily roster re-sync fires at 8 AM local time (see `scheduleDailyRefresh` in AppState)
- UserDefaults keys: `rosterURL`, `selectedTeamID`, `hideBenchPlayers`
- `docs/` is gitignored - design doc won't exist on fresh clones
- Fantrax `getTeamRosterInfo` defaults to NEXT period's lineup, not today's - must pass `period` param with today's period number
- Fantrax `statusId` (1=active, 2=reserve, 3=IR, 9=minors) reflects the requested period's lineup setting
- When player visibility is wrong, check `hideBenchPlayers` + `rosterStatus` first - the bench filter applies to all sections
- Use Console.app to verify runtime state - add targeted prints rather than guessing from code review
- MLB has no public WebSocket/push API - `ws.statsapi.mlb.com` requires internal auth. All live data must be polled via REST
- `/api/v1.1/game/{gamePk}/feed/live/diffPatch?startTimecode=X&endTimecode=Y` returns RFC 6902 JSON patches - used by GameMonitor for efficient polling
- diffPatch temporarily returns full feed objects (dict instead of array) during game phase transitions (inning changes, etc.) - this resolves itself after a few cycles
- `metaData.timeStamp` (format: `YYYYMMDD_HHMMSS` UTC) is used as the startTimecode for diffPatch requests
- `metaData.wait` in live feed response is MLB's suggested poll interval (typically 10s) - we poll at 10s
- `schedulePreGameRefresh` must not call `resyncRoster` when games already started - causes an infinite restart loop that cancels in-flight network requests
- `GameMonitor.startMonitoring` calls `stopMonitoring` internally, which clears all state - seed data (e.g. `lineupPlayerIDs`) must be set AFTER calling `startMonitoring`
- Notifications use stable identifiers (`batting-<gamePk>-<playerID>`, `pitching-<gamePk>-<playerID>`, `notInLineup-<gamePk>-<playerID>`) so purge calls can match them - `handleStateTransition` in AppState is the purge hook
- macOS does NOT auto-remove notifications from Notification Center on click - `NotificationDelegate.didReceive` explicitly calls `removeDeliveredNotifications`
- `handleStateTransition` spawns async Tasks that can interleave during `await` points - after any async notification send, re-check state via `isStillActive` and purge if changed, otherwise stale notifications stick
- Xcode debug console filter is substring-only (no regex) - log prefixes that share a common substring like `Notification` (e.g. `[Notifications]`, `[Notification Transition]`) let a single filter capture related logs

## Important Edge Cases
Documented in the design doc. Key ones:
- Ohtani two-way player: strip -P/-H/-DH suffixes, deduplicate by MLB ID
- Same-name players: disambiguate using team
- Periods in names: strip before MLB API search
- ATH/OAK both map to Athletics
