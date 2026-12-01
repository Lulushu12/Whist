# Whist & Rentz

Scorekeeper for Romanian Whist and Rentz: configurable rules, undo and edit
with recompute, resume unfinished games, JSON backup. Installable as a PWA and
as an Android APK; all data stays on the device.

- **Web:** https://lulushu12.github.io/Whist/
- **Android:** [whist.apk](https://github.com/Lulushu12/Whist/releases/download/whist-latest/whist.apk), rebuilt on every push to `main`

Part of the Life Architecture app suite: it is built on
[LA-Shared](https://github.com/Lulushu12/LA-Shared) and shares its origin, so
its storage, with the other apps at `lulushu12.github.io`. It moved here from
`apps/whist` in [life-architecture](https://github.com/Lulushu12/life-architecture)
with its history. It is also the suite's reference app: new apps copy its
setup (see LA-Shared's `ADOPTION.md`).

## Development

```sh
npm install
npm run dev        # http://localhost:5173/Whist/
npm run build
npm run apk        # debug APK via Capacitor (needs the Android SDK)
```

There is no test suite; CI checks that the web and Android builds succeed.

## Deployment

- `deploy.yml` builds and publishes to the `gh-pages` branch on every push to
  `main`, after the build check passes.
- `android.yml` builds the APK and attaches it to the `whist-latest` Release.
  Without the `ANDROID_KEYSTORE_*` secrets it builds a debug APK.
