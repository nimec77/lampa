# TorServer Link Parsers — Debug Logging & Copy-Magnet UI

**Date:** 2026-04-13
**Target:** this repo (a Lampa bundle distribution), running locally via `python3 -m http.server 8080`
**Status:** design approved

## Motivation

Understand exactly what data the Lampa torrent-parser pipeline passes to backends and what it returns, and make the resulting magnet links directly accessible for copying from the UI.

## Key finding: the "plugins" are not the parsers

The screenshot shows two Lampa plugins (`https://lampame.github.io/main/pubtorr.js` and `http://cub.red/plugin/etor`). Neither of them actually parses torrent sources. Their real roles:

- **`etor`** — three-line stub. Sets `window.lampa_settings.torrents_use = true`, `demo = false`, `read_only = false`. This only *enables* the built-in torrent UI; it does nothing else.
- **`pubtorr.js`** — a loader for `pubtorr/pubtorr.js`, which is a Lampa settings-panel extension. It lets the user pick from a list of public Jackett / Prowlarr instances and writes `jackett_url`, `jackett_key`, `prowlarr_url`, `prowlarr_key`, `parser_torrent_type`, `parser_use_link` into `Lampa.Storage`. No HTTP parsing happens inside the plugin.

**The actual parsing lives in core Lampa** (`app.min.js`, `Parser` module, roughly lines 36300–36705). The plugins are configurators; the core does the work.

## Current pipeline (as-is)

### Entry point

`Parser.get(object, oncomplete, onerror)` at `app.min.js:36400`. Dispatches on `Storage.field('parser_torrent_type')` to one of three per-backend functions:

| Backend | Function | URL pattern |
|---|---|---|
| Jackett | `jackett()` @ 36537 | `{base}/api/v2.0/indexers/{all\|status:healthy}/results?apikey=…&Query=…&title=…&title_original=…&year=…&Category[]=2000\|5000[,5070]` |
| Prowlarr | `prowlarr()` @ 36582 | `{base}/api/v1/search?apikey=…&query=…&type=search\|tvsearch&categories=5000\|5070` |
| TorrServer | `torrserver()` @ 36657 | `{base}/search/?query=…` |

Multi-link fan-out: `selectParserLinks('jackett'\|'prowlarr')` returns up to two configured endpoints (rank 0 and rank 1) based on `parser_use_link` = `one` / `two` / `all`. Results are deduped by `resultKey()` and merged via `mergeResults()`, preferring the lower `source_rank`, then the newer `checked_at`.

### Input (to `Parser.get`)

`object` = the Lampa activity object. Used fields:
- `object.search` — query string (usually `movie.title` or a user-edited variant)
- `object.movie` — TMDB object: `title`, `original_title`, `first_air_date`, `release_date`, `original_language`, `genres`, `number_of_seasons`, `number_of_episodes`, `original_name`, `id`
- `object.from_search`, `object.clarification`, `object.other` — flow flags that affect which URL params are appended

### Output (normalized shape)

All three backends return `{Results: [item, …]}` where each item is:
```
{
  Title, Tracker, Size, MagnetUri,
  PublishDate, PublisTime, Seeders, Peers,
  hash, viewed, checked_at, source_rank,
  size (pre-formatted human-readable string),
  // jackett-only extra: CategoryDesc, Link (.torrent URL fallback)
}
```

### UI consumption

- `app.min.js:37138` — `Parser.get(object, function (data) { results = data; this.build(); … })`
- `app.min.js:37660` — `this.append(items)` renders each item into `Template.get('torrent', element)` and wires `hover:enter` (starts playback via `Torrent.start`) and `hover:long` (shows a 3-item context menu: Add to "My Torrents" / Mark / Unmark).

### Utilities already in the bundle
- `Utils$1.copyTextToClipboard(text, success, error)` @ 4275 — `document.execCommand('copy')` + hidden textarea fallback.
- Translation keys `copy_secuses` ("Link copied to clipboard" / "Ссылка скопирована в буфер обмена") and `copy_error` are already defined in `lang/en.js` and `lang/ru.js`.
- `Noty.show(text)` — the standard Lampa toast (used throughout for confirmations).

## Approach

**Direct edits to the distribution bundle `app.min.js`, plus two translation keys.**

Rationale: the repo's established distribution model is patched-bundle (CLAUDE.md confirms; recent commit history confirms). Target is local-only (`python3 -m http.server`), so a standalone plugin's cross-version-survival advantage doesn't apply. Additionally, the merged post-dedup log point requires patching `Parser.get`, which has no public `Lampa.Listener` event — a plugin-only approach would cover at most half the feature cleanly.

## Design — detailed

### Files modified
1. `app.min.js` — 8 anchor insertions (4 parser logs + 1 menu entry + 1 handler clause + 2 translation entries in the inline `var ru` and `var en` objects).
2. `assembly.json` — bump `app_version`, `app_digital`, `time`, `hash` per the CLAUDE.md convention.

**Note on translations:** despite the `lang/` directory containing `en.js` / `ru.js` / etc., those files are a source-tree artifact that is **not loaded at runtime** in this distribution repo (no `import`, no `<script>` tag, no `Lang.AddTranslation` call referencing them). The live translation maps are the inline `var ru = {...}` object at `app.min.js:42951` and `var en = {...}` at `app.min.js:44173`, bound to `langs.ru` and `langs.en` via `Object.defineProperty` getters at lines 45379–45388. The `translate(name, code)` function reads `langs[code][name]` and falls back to `langs['ru'][name]` for any other language code (`lang_default = 'ru'`). Adding the key to `ru` and `en` is therefore sufficient; all other locales gracefully fall back to the ru string.

### Anchor points in `app.min.js`

Each anchor is a long, unique substring taken from the bundle in its current state. All five verified unique via search before writing.

| # | Near line | Anchor substring (unique) | Role |
|---|---|---|---|
| 1 | 36574 | `element.source_rank = source_rank;\n        });\n        oncomplite(json);` | Insert Jackett log immediately before `oncomplite(json)` |
| 2 | 36627 | `oncomplite({\n          Results: json.filter(function (e) {\n            return e.protocol === 'torrent';` | Insert Prowlarr log right before the `oncomplite({…})` call |
| 3 | 36670 | `oncomplite({\n          Results: json.map(function (e) {\n            var hash = Utils$1.hash(e.Title);` | Insert TorrServer log right before the `oncomplite({…})` call |
| 4 | 37138 | `Parser.get(object, function (data) {\n        results = data;` | Insert merged-results log as the first line inside the completion callback |
| 5 | 37783, 37807 | menu array: `unmark: true\n          }];` and switch clause: `} else if (a.unmark) {` | Append "Copy magnet" menu entry to the `menu` array and add the handler clause in `onSelect` |

### Patch 1 — Jackett per-backend log

Inside `jackett()` response handler (`app.min.js:36563`), insert one line immediately before `oncomplite(json);`:

```js
console.log('[TorrParser] jackett @', base_url, '→', json.Results.length, 'results', { query: params.search, rank: source_rank, Results: json.Results });
```

### Patch 2 — Prowlarr per-backend log

Inside `prowlarr()` handler, insert immediately before the `oncomplite({Results: json.filter(…).map(…)})` call:

```js
console.log('[TorrParser] prowlarr @', base_url, '→', json.length, 'raw results', { query: params.search, rank: source_rank, raw: json });
```

(Logs `json` *before* mapping so you see Prowlarr's native shape including `protocol`, `indexer`, `downloadUrl`.)

### Patch 3 — TorrServer per-backend log

Inside `torrserver()` handler, insert immediately before its `oncomplite({Results: json.map(…)})` call:

```js
console.log('[TorrParser] torrserver @', base_url, '→', json.length, 'raw results', { query: params.search, raw: json });
```

### Patch 4 — merged log

At the top of the `Parser.get` completion callback (line 37138), immediately after `results = data;`, insert:

```js
console.log('[TorrParser] merged →', data.Results.length, 'unique items for', object.search, data.Results);
```

### Patch 5 — "Copy magnet link" context menu entry

In the `hover:long` handler at line 37781, after the existing three-entry `menu` array initializer and before `Lampa.Listener.send('torrent', {type: 'onlong', …})`, conditionally append a fourth entry:

```js
var copyable = element.MagnetUri || element.Link;
if (copyable) {
  menu.push({
    title: Lang.translate('torrent_parser_copy_magnet'),
    subtitle: String(copyable).slice(0, 60),
    copylink: true
  });
}
```

In the `onSelect` callback of the same `Select.show(…)` (line 37807), after the existing `a.tomy` / `a.mark` / `a.unmark` branches and before `Controller.toggle(enabled);`, add:

```js
} else if (a.copylink) {
  Utils$1.copyTextToClipboard(element.MagnetUri || element.Link, function () {
    Noty.show(Lang.translate('copy_secuses'));
  }, function () {
    Noty.show(Lang.translate('copy_error'));
  });
}
```

### Translation additions

Inside `app.min.js`'s inline `var ru = { ... }` object (around line 43912, alongside the existing `copy_*` keys):
```js
torrent_parser_copy_magnet: 'Копировать magnet-ссылку',
```

Inside `app.min.js`'s inline `var en = { ... }` object (around line 44968, alongside the existing `copy_*` keys):
```js
torrent_parser_copy_magnet: 'Copy magnet link',
```

### `assembly.json` bump

Per CLAUDE.md: increment `app_version`, set new `app_digital`, refresh `time` (epoch ms) and `hash`. `css_version` and `css_digital` stay unchanged (no CSS edits).

## Error handling & edge cases

| Case | Behavior |
|---|---|
| Item has no `MagnetUri` and no `Link` | 4th menu entry is not added; menu stays at 3 entries. |
| `copyTextToClipboard` fails (no clipboard permission) | Error callback fires → `Noty.show('Link copy failed')` toast. No silent failure. |
| `Link` is an http URL to a `.torrent` file (Jackett fallback) | Copied as-is. Desktop torrent clients accept both schemes. |
| Backend returns zero results | Per-backend log shows `0 results`; merged log shows `0`; UI shows existing empty state (`this.empty(…)`). Menu never shown because no rows rendered. |
| Backend network error | Existing `onerror` path unchanged. No additional `console.error` — the existing `Lang.translate('torrent_parser_no_responce')` error toast is already surfaced. |
| `pubtorr` fans out to two Jackett mirrors (rank 0 + rank 1) | Patch 1 fires twice with different `base_url` and `rank` values; Patch 4 fires once with the merged (deduped) count. |

## Verification plan

Manual, in Chromium with DevTools open. Served via `python3 -m http.server 8080` from the repo root.

**Preconditions:**
1. First load: Settings → enable `torrents_use` (or install the `etor` plugin URL once).
2. Settings → Parser → set `parser_torrent_type` to a reachable backend (e.g. public `jac.red` Jackett, or a local TorrServer).

**Golden path (all must pass):**

| # | Step | Expected |
|---|---|---|
| 1 | Reload, open any movie, click "Torrents" | Patch 1/2/3 logs fire for the active backend with URL and count; patch 4 logs the merged count |
| 2 | Expand a logged `Results` entry in DevTools | Object has `Title, Tracker, Size, MagnetUri, Seeders, Peers, hash, source_rank` |
| 3 | Long-press a torrent row (or hold-click on desktop) | 4-item context menu; 4th entry reads "Copy magnet link" / "Копировать magnet-ссылку" with a 60-char magnet preview as subtitle |
| 4 | Select "Copy magnet link" | Noty toast "Link copied to clipboard"; paste into a text field yields the full magnet URI |
| 5 | Switch UI language (ru ↔ en) | Menu title and toast both localize correctly |
| 6 | Long-press a row whose item has no MagnetUri and no Link | Menu shows only 3 entries (no "Copy magnet") |
| 7 | Regression: Add to My Torrents / Mark / Unmark | All three still function |
| 8 | Configure pubtorr to fan out to two Jackett mirrors (parser_use_link = all) | Patch 1 logs twice with different `rank`; patch 4 logs merged count ≤ sum of the two |

**Bundle sanity after each Edit:**
- DevTools Console shows no `Uncaught SyntaxError` on reload.
- `grep -c '\[TorrParser\]' app.min.js` returns `4`.

**Rollback drill (run once before first test):**
- `git diff app.min.js | wc -l` — confirm diff size is in the ballpark of 40–50 lines.
- Confirm `git checkout -- app.min.js assembly.json` cleanly reverts.

## Explicitly out of scope

- Tizen / WebOS browser testing. CLAUDE.md flags them as the tightest constraint, but the target is local-only and we only use APIs already used elsewhere in the bundle on those platforms.
- Automated tests. The repo has no test runner.
- In-app debug panel (a raw-results viewer inside Lampa's UI, independent of DevTools). Deferred as YAGNI; local DevTools covers the diagnostic need.
- Refactoring the `Parser` module or any other cleanup beyond the five anchor insertions.
