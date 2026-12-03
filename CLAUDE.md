# Notes for Claude

## The app

Scorekeeper for Romanian Whist and Rentz: configurable rules, undo and edit
with recompute, resume unfinished games, backups. Data in localStorage under
`whist-rentz-v1`. Web at `/Whist/`, APK on the `whist-latest` Release.

It is the suite's reference app: new apps copy its setup (dependency set,
Vite `base` per mode, the `@shared` alias, `sharedSw({ name })`, a config
snapshot per record with totals derived on read, one localStorage key
written through on every change via `createStore`). Keep it a clean example.

## Checks before pushing

There is no test suite. CI checks `npm run build` and
`npx vite build --mode android`. For behaviour changes, run the app with
`npx vite preview` and drive it with Playwright, and check scoring by hand
against the rules in the code.
## Part of a suite

This app is one of several personal apps that used to live together in
`Lulushu12/life-architecture` (LA) and now each have their own repo:
Chess, Ortho, Whist, Puzzles and Food, plus LA itself (Life Architecture,
Breathe, Focus). They share:

- **LA-Shared** (`Lulushu12/LA-Shared`): UI, store, backup panel, event
  ledger and the service-worker Vite plugin, installed from a git tag
  (`"@lulushu12/la-shared": "github:Lulushu12/LA-Shared#vX.Y.Z"` in
  `package.json`) and aliased as `@shared`. Change shared code in LA-Shared,
  tag a new version there, then bump the tag here; don't copy shared code in.
- **One origin**, `lulushu12.github.io`, so localStorage and CacheStorage are
  shared by every app. Never clear caches by a name prefix you don't own, and
  never assume a storage key is private to this app.
- **Cross-repo changes** (LA-Shared bumps, signing keys, moving apps) are
  coordinated from one place rather than from each app's thread. If a task
  needs another repo, say so instead of reaching into it.

## Working here (Claude Code cloud sessions)

- The network proxy blocks `*.github.io`, so the live site can't be loaded
  from here. Check a deploy with
  `gh api "repos/Lulushu12/<repo>/deployments?environment=github-pages&per_page=1"`
  and its `/statuses`.
- These are refused from here and need the user: creating tags, deleting
  branches, changing repo settings (Pages, visibility, default branch),
  reading or setting Actions secrets, the Pages API.
- Chromium is pre-installed at `/opt/pw-browsers/chromium`. If the pinned
  `@playwright/test` can't find its browser, copy `playwright.config.js` to a
  temporary config outside the repo with
  `launchOptions: { executablePath: "/opt/pw-browsers/chromium" }`. Never run
  `playwright install`. Plain `require('playwright')` scripts work as is.
- `vite build --mode android` overwrites `dist/` without a service worker;
  rebuild for the web before serving `dist/` to test offline behaviour.

## Android

Capacitor wraps the same web build. `android.yml` builds the APK on every
push to `main` and attaches it to the `<app>-latest` Release (a fixed URL).
The version is hardcoded for now (`versionCode 1`, `versionName "1.0"` in
`android/app/build.gradle`), so every APK has the same version. PR #1 makes
it come from the workflow run number; update this once it merges. Builds are
signed with the
suite's one release key when the four `ANDROID_KEYSTORE_*` repository
secrets are set, otherwise with a throwaway debug key (and then an update
can't install over the previous APK: the user has to back up, uninstall,
reinstall and restore).
