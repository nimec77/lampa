# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo actually is

This is a **deployment/distribution** repo for the Lampa app (a movie/TV catalog frontend for smart TVs, set-top boxes, and mobile devices). It contains compiled artifacts meant to be hosted as static files — **not** the source tree.

- Canonical source lives upstream: https://github.com/yumata/lampa-source
- `app.min.js` (~1.9 MB) and `css/app.css` (~380 KB) are minified bundles. There is no build pipeline in this repo — no `package.json`, no source files, no test runner. Code changes ship as direct edits to the minified bundle (see commit history: bugfixes land as modifications to `app.min.js` / `app.css`).
- When you bump the bundle, also update `assembly.json` (`app_version`, `css_version`, `app_digital`, `css_digital`, `time`, `hash`) — the running app reads this for update detection.

## Commands

Build and run via Docker (the only first-class workflow in the repo):

```bash
# Build — {domain} is substituted into msx/start.json at image build time
docker build --build-arg domain=your.domain.tld -t lampa .

# Run
docker run -p 8080:80 -d --restart unless-stopped -it --name lampa lampa
```

For quick local testing, any static file server over the repo root works (`python3 -m http.server 8080`, etc.). The app is a pure client-side SPA — no backend code lives here.

If editing `msx/start.json` directly, replace `{domain}` and `{PREFIX}` with your host values; do **not** commit the substituted file — those tokens are filled at Docker build time via `sed` (see `Dockerfile`).

## Boot flow (`index.html`)

`index.html` is the entry point and its loader has one non-obvious branch:

1. Vendor libs load first in a fixed order: `webos/webOSTV.js` → `vender/jquery` → `notify` → `scrollbar` → `navigator` → `keypad`. Preserve this order — `navigator.js` (TV remote navigation) and the notify/scrollbar plugins assume jQuery is already on `window`.
2. If running inside an Android WebView that exposes `AndroidJS.getLampaURL()` returning an http(s) URL, the loader will fetch `lampainit.js` + `app.min.js` (and `css/app.css`) from that remote URL instead of the local bundle, with a fallback chain (`<url>/` → `<url>/lampa-main/` → local). This lets an Android host override the bundled build at runtime. Local static hosting just falls through to `loadCurrentLampa()`.
3. `cache_version` in `index.html` rotates every 15 minutes to bust CDN caches for `app.min.js`.

## Directory map (non-obvious bits only)

- `vender/` — bundled third-party libs loaded by `index.html`. `navigator/` implements spatial/remote-control focus navigation used throughout the TV UI.
- `webos/` — LG WebOS TV SDK shims. Loaded unconditionally before the app; it no-ops on non-WebOS devices.
- `msx/start.json` — launcher manifest for the Media Station X platform. Uses `{PREFIX}` / `{domain}` placeholders resolved at Docker build time.
- `lang/` — UI translations (ru, en, be, bg, cs, fr, he, pt, ro, uk, zh, plus `meta.js`). These are consumed by `app.min.js`, not by the shell HTML.
- `youtube.html` — standalone YouTube iframe bridge used when embedding the YT player directly in the main page won't work (certain TV browsers).
- `assembly.json` — version metadata; bump when shipping.

## Devices / targets

Runtime targets per `README.md`: LG WebOS, Samsung Tizen, MSX, Android, macOS, Windows. Any change that touches the boot flow, vendor load order, or `webos/` shim should be considered against WebOS/Tizen TV browsers (older WebKit), which are the tightest constraint.
