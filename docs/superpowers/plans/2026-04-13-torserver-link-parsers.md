# TorServer Link Parsers — Debug Logging & Copy-Magnet UI — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Patch Lampa's `app.min.js` to (a) log every torrent-parser HTTP round-trip to the browser console, and (b) add a "Copy magnet link" item to each torrent row's long-press context menu.

**Architecture:** Direct edits to the minified distribution bundle (matches this repo's established patched-bundle distribution model per `CLAUDE.md`). Each edit uses a long, unique substring as an anchor that survives in the minified file because the target code contains user-visible string literals and translation-key identifiers that are not minified. Translations are added inline to the `var ru` and `var en` objects in `app.min.js` (the `lang/*.js` directory is a source-tree artifact not loaded at runtime in this distribution).

**Tech Stack:** Vanilla JS inside Lampa's prebuilt `app.min.js`, `document.execCommand('copy')` via the existing `Utils$1.copyTextToClipboard` helper, the existing `Noty.show` toast, and the existing `Lang.translate` i18n system. No new dependencies.

**Reference spec:** `docs/superpowers/specs/2026-04-13-torserver-link-parsers-design.md`.

---

## File Structure

| File | Role | Edits in this plan |
|---|---|---|
| `app.min.js` | Lampa runtime bundle | 8 targeted insertions across 4 regions: 2 translation keys (lines ~43912 ru, ~44968 en), 4 parser log points (lines ~36574, ~36627, ~36670, ~37139), 1 menu entry + 1 handler clause (~37794 and ~37814) |
| `assembly.json` | Version manifest read for update detection | Bump `app_version`, `app_digital`, `time`, `hash` |
| *(unchanged)* `lang/en.js`, `lang/ru.js`, etc. | Source-tree translations — **not loaded at runtime in this repo**, so no edits | — |

Each insertion is additive — no existing code is rewritten or deleted — which keeps the diff small and reversible.

---

## Task 1: Baseline sanity check

**Files:** *(read-only)*

- [ ] **Step 1.1: Confirm working tree is clean on `main` at the spec commit**

Run: `cd /Users/comrade77/IdeaProjects/lampa && git status --short`
Expected: Shows at most the brainstormed spec (`docs/superpowers/specs/2026-04-13-torserver-link-parsers-design.md`) and this plan — no unrelated local changes to `app.min.js`.

If the spec isn't committed yet, commit it first:
```bash
git add docs/superpowers/specs/2026-04-13-torserver-link-parsers-design.md docs/superpowers/plans/2026-04-13-torserver-link-parsers.md
git commit -m "Add TorServer link parsers design + plan"
```

- [ ] **Step 1.2: Confirm the anchor substrings exist exactly once in the current `app.min.js`**

Run each of these and confirm each prints `1`:
```bash
grep -c "copy_secuses: 'Ссылка скопирована в буфер обмена'" app.min.js
grep -c "copy_secuses: 'Link copied to clipboard'" app.min.js
grep -c "element.source_rank = source_rank;" app.min.js
grep -c "return e.protocol === 'torrent';" app.min.js
grep -c "Parser.get(object, function (data) {" app.min.js
grep -c "torrent_parser_label_cancel_descr" app.min.js
grep -c "_this4.mark(element, item, false);" app.min.js
```
Expected: each command prints `1`. If any prints `0` or `>1`, stop and re-investigate — the bundle has drifted from the spec's state and the anchors need to be recomputed.

- [ ] **Step 1.3: Record baseline confirmation**

No commit. This is a read-only preflight.

---

## Task 2: Add `torrent_parser_copy_magnet` translation keys

**Files:**
- Modify: `app.min.js` at the inline `var ru` object (~line 43912) and the inline `var en` object (~line 44968)

- [ ] **Step 2.1: Insert the Russian translation**

Use Edit with the following exact strings:

`old_string`:
```
    copy_error: 'Ошибка при копирование ссылки',
    copy_link_buffer: 'Скопировать ссылку',
```

`new_string`:
```
    copy_error: 'Ошибка при копирование ссылки',
    copy_link_buffer: 'Скопировать ссылку',
    torrent_parser_copy_magnet: 'Копировать magnet-ссылку',
```

- [ ] **Step 2.2: Insert the English translation**

Use Edit with the following exact strings:

`old_string`:
```
    copy_secuses: 'Link copied to clipboard',
    copy_error: 'Error copying link',
```

`new_string`:
```
    copy_secuses: 'Link copied to clipboard',
    copy_error: 'Error copying link',
    torrent_parser_copy_magnet: 'Copy magnet link',
```

- [ ] **Step 2.3: Verify both insertions landed**

Run: `grep -c "torrent_parser_copy_magnet" app.min.js`
Expected: `2` (one in ru block, one in en block).

Also run: `node -e "require('fs').readFileSync('app.min.js','utf8')" 2>&1 | head -5`
Expected: no output (the file reads cleanly as UTF-8). This is a quick sanity check — it does not parse the JS, but catches any byte-level corruption.

- [ ] **Step 2.4: Commit**

```bash
git add app.min.js
git commit -m "Add torrent_parser_copy_magnet translation (ru/en)"
```

---

## Task 3: Log Jackett parser responses

**Files:**
- Modify: `app.min.js` inside the `jackett()` function (~line 36574)

- [ ] **Step 3.1: Insert the Jackett log**

Use Edit with the following exact strings:

`old_string`:
```
          element.source_rank = source_rank;
        });
        oncomplite(json);
```

`new_string`:
```
          element.source_rank = source_rank;
        });
        console.log('[TorrParser] jackett @', base_url, '→', json.Results.length, 'results', { query: params.search, rank: source_rank, Results: json.Results });
        oncomplite(json);
```

- [ ] **Step 3.2: Verify**

Run: `grep -c "\[TorrParser\] jackett" app.min.js`
Expected: `1`.

- [ ] **Step 3.3: Commit**

```bash
git add app.min.js
git commit -m "Log Jackett parser responses to console"
```

---

## Task 4: Log Prowlarr parser responses

**Files:**
- Modify: `app.min.js` inside the `prowlarr()` function (~line 36627)

- [ ] **Step 4.1: Insert the Prowlarr log**

Use Edit with the following exact strings:

`old_string`:
```
      if (Array.isArray(json)) {
        var checked_at = Date.now();
        oncomplite({
          Results: json.filter(function (e) {
            return e.protocol === 'torrent';
```

`new_string`:
```
      if (Array.isArray(json)) {
        var checked_at = Date.now();
        console.log('[TorrParser] prowlarr @', base_url, '→', json.length, 'raw results', { query: params.search, rank: source_rank, raw: json });
        oncomplite({
          Results: json.filter(function (e) {
            return e.protocol === 'torrent';
```

- [ ] **Step 4.2: Verify**

Run: `grep -c "\[TorrParser\] prowlarr" app.min.js`
Expected: `1`.

- [ ] **Step 4.3: Commit**

```bash
git add app.min.js
git commit -m "Log Prowlarr parser responses to console"
```

---

## Task 5: Log TorrServer parser responses

**Files:**
- Modify: `app.min.js` inside the `torrserver()` function (~line 36670)

- [ ] **Step 5.1: Insert the TorrServer log**

Use Edit with the following exact strings:

`old_string`:
```
    network$2["native"](u, function (json) {
      if (Array.isArray(json)) {
        var checked_at = Date.now();
        oncomplite({
          Results: json.map(function (e) {
            var hash = Utils$1.hash(e.Title);
```

`new_string`:
```
    network$2["native"](u, function (json) {
      if (Array.isArray(json)) {
        var checked_at = Date.now();
        console.log('[TorrParser] torrserver @', base_url, '→', json.length, 'raw results', { query: params.search, raw: json });
        oncomplite({
          Results: json.map(function (e) {
            var hash = Utils$1.hash(e.Title);
```

- [ ] **Step 5.2: Verify**

Run: `grep -c "\[TorrParser\] torrserver" app.min.js`
Expected: `1`.

- [ ] **Step 5.3: Commit**

```bash
git add app.min.js
git commit -m "Log TorrServer parser responses to console"
```

---

## Task 6: Log merged (post-dedup) parser results

**Files:**
- Modify: `app.min.js` inside the `Parser.get` completion callback at the torrents-component call site (~line 37138)

- [ ] **Step 6.1: Insert the merged-results log**

Use Edit with the following exact strings:

`old_string`:
```
      Parser.get(object, function (data) {
        results = data;

        _this2.build();
```

`new_string`:
```
      Parser.get(object, function (data) {
        results = data;
        console.log('[TorrParser] merged →', data.Results.length, 'unique items for', object.search, data.Results);

        _this2.build();
```

- [ ] **Step 6.2: Verify**

Run: `grep -c "\[TorrParser\] merged" app.min.js`
Expected: `1`.

Also run the grand total check: `grep -c "\[TorrParser\]" app.min.js`
Expected: `4` (jackett + prowlarr + torrserver + merged).

- [ ] **Step 6.3: Commit**

```bash
git add app.min.js
git commit -m "Log merged parser results after dedup"
```

---

## Task 7: Add "Copy magnet link" to the torrent row long-press menu

**Files:**
- Modify: `app.min.js` in two places within the torrent-row `hover:long` handler (~lines 37794 and 37814) — a menu-entry insertion and an `onSelect` handler clause

Both insertions are logically one feature and MUST ship together (a menu entry without its handler is a dead click; a handler without the entry is dead code). Stage both Edits, then commit once.

- [ ] **Step 7.1: Append the "Copy magnet link" entry to the menu array**

Use Edit with the following exact strings:

`old_string`:
```
            title: Lang.translate('torrent_parser_label_cancel_title'),
            subtitle: Lang.translate('torrent_parser_label_cancel_descr'),
            unmark: true
          }];
          Lampa.Listener.send('torrent', {
```

`new_string`:
```
            title: Lang.translate('torrent_parser_label_cancel_title'),
            subtitle: Lang.translate('torrent_parser_label_cancel_descr'),
            unmark: true
          }];
          var copyable = element.MagnetUri || element.Link;
          if (copyable) {
            menu.push({
              title: Lang.translate('torrent_parser_copy_magnet'),
              subtitle: String(copyable).slice(0, 60),
              copylink: true
            });
          }
          Lampa.Listener.send('torrent', {
```

- [ ] **Step 7.2: Add the `copylink` branch to the onSelect handler**

Use Edit with the following exact strings:

`old_string`:
```
              } else if (a.mark) {
                _this4.mark(element, item, true);
              } else if (a.unmark) {
                _this4.mark(element, item, false);
              }

              Controller.toggle(enabled);
```

`new_string`:
```
              } else if (a.mark) {
                _this4.mark(element, item, true);
              } else if (a.unmark) {
                _this4.mark(element, item, false);
              } else if (a.copylink) {
                Utils$1.copyTextToClipboard(element.MagnetUri || element.Link, function () {
                  Noty.show(Lang.translate('copy_secuses'));
                }, function () {
                  Noty.show(Lang.translate('copy_error'));
                });
              }

              Controller.toggle(enabled);
```

- [ ] **Step 7.3: Verify**

Run: `grep -c "copylink: true" app.min.js`
Expected: `1`.

Run: `grep -c "a.copylink" app.min.js`
Expected: `1`.

Run: `grep -c "torrent_parser_copy_magnet" app.min.js`
Expected: `3` (2 translation entries from Task 2 + 1 menu title reference from Task 7.1).

- [ ] **Step 7.4: Commit**

```bash
git add app.min.js
git commit -m "Add Copy magnet link to torrent row long-press menu"
```

---

## Task 8: Bump `assembly.json`

**Files:**
- Modify: `assembly.json` (replace the whole file — it's 8 lines)

`assembly.json` currently reads:
```json
{
    "app_version": "3.1.8",
    "css_version": "3.1.8",
    "css_digital": 318,
    "app_digital": 318,
    "time": 1776061873878,
    "hash": "d616d2593ed92e488bcaa3c5a18bec5b"
}
```

Per `CLAUDE.md`: bump `app_version`, `app_digital`, `time`, `hash` (we did not change CSS, so `css_version` and `css_digital` stay at `318`). The `hash` field is the md5 of `app.min.js`.

- [ ] **Step 8.1: Compute the new `hash` and `time` values**

Run:
```bash
cd /Users/comrade77/IdeaProjects/lampa
NEW_HASH=$(md5 -q app.min.js)
NEW_TIME=$(python3 -c 'import time; print(int(time.time()*1000))')
echo "hash=$NEW_HASH time=$NEW_TIME"
```
Expected output: a 32-hex-char string and a 13-digit integer, e.g. `hash=a1b2c3... time=1776...`.

- [ ] **Step 8.2: Rewrite `assembly.json`**

Use Write with the following content (substituting the `$NEW_HASH` and `$NEW_TIME` values from Step 8.1):
```json
{
    "app_version": "3.1.9",
    "css_version": "3.1.8",
    "css_digital": 319,
    "app_digital": 319,
    "time": <NEW_TIME>,
    "hash": "<NEW_HASH>"
}
```

- [ ] **Step 8.3: Verify valid JSON**

Run: `python3 -c "import json; print(json.load(open('assembly.json')))"`
Expected: dict prints without error, `app_version` is `3.1.9`, `app_digital` is `319`.

- [ ] **Step 8.4: Commit**

```bash
git add assembly.json
git commit -m "Bump assembly to 3.1.9 for torrent-parser logging + copy-magnet"
```

---

## Task 9: End-to-end manual verification

**Files:** *(verification only; no code changes)*

This runs the spec's "Verification plan" in full. Do all steps in one browser session with DevTools open.

- [ ] **Step 9.1: Start the static server**

Run: `cd /Users/comrade77/IdeaProjects/lampa && python3 -m http.server 8080 &`
Then open `http://localhost:8080/` in a Chromium-based browser. Open DevTools → Console.
Expected: Lampa boots. No `Uncaught SyntaxError`, no `Loader error-load-script` messages.

- [ ] **Step 9.2: Ensure torrents are enabled and a parser is configured**

In the Lampa UI: Settings → ensure `torrents_use` is on (if not, install the `etor` plugin URL `http://cub.red/plugin/etor` once via Plugins to flip the switch).
Settings → Parsers → set `parser_torrent_type` to a reachable backend. Fastest option: install `https://lampame.github.io/main/pubtorr.js` via Plugins, then pick a public Jackett (e.g. `jac.red`) from its health-checked list.

- [ ] **Step 9.3: Golden path — open a movie's torrent list**

Open any movie → click "Torrents" (or the torrent-list icon).

Expected in the Console:
- One `[TorrParser] jackett @ <url> → <N> results { query: ..., rank: 0, Results: [...] }` line (or `prowlarr` / `torrserver` depending on backend).
- One `[TorrParser] merged → <N> unique items for <query> [...]` line.
- If `parser_use_link` = `all` and two Jackett URLs are configured, the per-backend line appears twice (rank 0 and rank 1), and the merged count is ≤ sum of the two.
- Expanding `Results` in DevTools shows objects with `Title`, `Tracker`, `Size`, `MagnetUri`, `Seeders`, `Peers`, `hash`, `source_rank`.

- [ ] **Step 9.4: Long-press any torrent row**

On desktop: click and hold the row for ~1 second. On a remote: long-press the OK button.
Expected: 4-item context menu. 4th entry reads:
- ru UI: "Копировать magnet-ссылку" with subtitle showing first 60 chars of the magnet.
- en UI: "Copy magnet link" with same subtitle.

- [ ] **Step 9.5: Copy a magnet**

Select the 4th entry. Expected: toast "Link copied to clipboard" / "Ссылка скопирована в буфер обмена". Paste into any text field → full magnet URI appears.

- [ ] **Step 9.6: Language switch regression**

Settings → Interface → change language (ru ↔ en). Reopen the torrent list. Long-press a row.
Expected: menu title and toast both re-localize correctly.

- [ ] **Step 9.7: No-magnet row**

Find a row whose item has no `MagnetUri` and no `Link` (rare — inspect via the console log: `data.Results.find(r => !r.MagnetUri && !r.Link)`). If no such row exists for the current movie, skip this step. Otherwise long-press it.
Expected: menu shows only the original 3 entries (no "Copy magnet link").

- [ ] **Step 9.8: Regression on existing menu entries**

Long-press a row and pick each of the original three: "Add to My Torrents" / "Mark" / "Unmark".
Expected: each still functions as before.

- [ ] **Step 9.9: Record success in a final commit (documentation-only, optional)**

If you want a git breadcrumb that verification passed, run:
```bash
git commit --allow-empty -m "Verify: torrent-parser logs + copy-magnet menu pass golden path"
```

This is optional — skip if the user prefers not to leave empty commits.

---

## Rollback

If any task fails or verification surfaces a problem, revert with:
```bash
git checkout -- app.min.js assembly.json
```
This discards only the uncommitted edits for the current task. To revert a whole committed task, `git revert <commit-sha>` keeps history clean; `git reset --hard HEAD~N` rewrites history (only use if not pushed).
