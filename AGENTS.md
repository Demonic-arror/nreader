# NReader — Project Handoff & Architecture Context

Created by **Demonic-arror** · MIT License (`LICENSE`).

This project is a lightweight, universal, zero-backend, local-first `.epub` and `.txt` novel reader and live editor built to run smoothly across Windows PC, Mac, Android, and iPhone with minimal RAM usage.

## Core Architecture (Single-File App: `index.html`)
- **Zero-backend, local-first, 100% offline:** Uses locally bundled `vendor/jszip.min.js` (`v3.10.1`), compiled `vendor/tailwind.css` (`v3.4.17`), and `vendor/nunito.css` + `.woff2` (zero external CDN calls!). Stores imported novels in `IndexedDB` (`NovelLiveDB_v1`, legacy DB name kept for backward compatibility) with an in-memory fallback, display preferences in `localStorage` (`novellive_prefs_v1`), and library-wide **`All Novels`** word rules in `localStorage` (`nreader_global_rules_v1`).
- **Library Homepage (default on launch, `#library-view`):**
  - Clean responsive poster-cover grid (3 columns mobile, up to 6 desktop), search by title/author/genre, sort (`recent`, `title`, `progress`, `chapters`), unread/remaining badges, `FULL`/`DONE` tags, quick `⋮` menu, resume pill, and drag-and-drop multi-file import.
- **Novel Detail Page (`#detail-view`):**
  - Opens when tapping any cover: centered cover (tap to change), title, author, multi-genre `<dc:subject>` tags, status (`Ongoing`/`Completed`/`Hiatus`), `Info` / `Chapters` / `Rules` underline tabs, editable description/synopsis (`<dc:description>` stripped safely via `DOMParser`), and sticky bottom action bar (`Cover` / `Continue Reading` / `Edit Info`).
- **Automatic EPUB Covers & Custom Cover Picker:**
  - `findEpubCoverEntry` checks EPUB 3 `properties="cover-image"`, EPUB 2 `<meta name="cover">`, cover XHTML `<img>`/`<svg><image>`, and `cover.*` fallback.
  - Compresses covers on-device via `<canvas>` (max `360×540` JPEG `0.78`) and backfills already-imported EPUBs once on load (`coverAutoChecked`).
  - Supports **No Background** (default when no cover exists), **Upload Image**, 6 **Solid Color** swatches, and **Use EPUB Cover**.
- **Update / Append Book & Fingerprinting:**
  - `analyzeBookUpdate` / `applyBookUpdate` support both **Replace & Sync** (full file, remaps `progress.chapterIndex` and `paragraphEdits` via title + opening-paragraph fingerprints) and **Append New Chapters** (partial file, skips overlapping duplicates and sets `hasAppendedChapters = true` so `.epub` export builds all chapters cleanly).
  - Smart duplicate detection on single-file import prompts Replace / Append / Separate Copy; Rules drawer includes **Copy from Book**.
- **Reader Quick-Nav & Chapter Names:**
  - `formatChapterLabel` renders clean `Ch X — Name` titles (deduping redundant `Chapter X:` prefixes) in both `#chapter-quick-jump` / `#qnav-chapter-select` and `#bottom-chapter-title` / `#quick-nav-chapter-title`.
  - Double-tap anywhere on `#reader-main` (touch + guarded `dblclick`, ignoring controls/selections/Edit Mode) slides up `#reader-quick-nav` with a 3-second auto-hide timer paused during interaction.
- **Exact Reading Progress Save & Resume:**
  - Tracks `chapterIndex`, `paragraphIndex`, and `scrollRatio` (debounced on scroll + immediate flush on `visibilitychange`, `pagehide`, switching books, or opening Library).
- **Sliding-Window Live Engine (`SlidingEngine`):**
  - Keeps original chapters untouched and applies `paragraphEdits` + `getEffectiveRules(book)` non-destructively.
  - Processes Chapter `N` immediately and pre-caches `N+1` and `N+2` in the background; keyed by `rulesVersion`, `globalRulesVersion`, and per-chapter edit timestamps.
- **Live Word Rules (`This Novel Only` / `All Novels`):**
  - Multi-variation matching (`+ Variation`, `rule.finds[]`, longest-first), whole-word/match-case flags, **Smart Guard** (no double-replacement), clickable replaced words even when highlights are off, and an iOS-style scope toggle (`This Novel Only` ↔ `All Novels`).
- **Full Paragraph Editing & Non-Destructive Delete:**
  - Distraction-free reading by default; **Edit Paragraphs: ON/OFF** toggle in Settings enables tap-to-edit with **Delete** (hidden while reading, compact restore row when editing) and **Reset**.
- **Display, Settings & Mobile Ergonomics:**
  - Settings gear icon in both Library and Reader top bars; hides reader-only **Edit Novel** tools on Library/Detail views.
  - `MutationObserver`-driven `body.modal-open` scroll & touch-bleed lock (`pointer-events: none` on background views, backdrop `touchmove` lock, `overscroll-behavior: contain`, `max-h-[85dvh]`, safe-area padding).
  - Light, Sepia, Dark + custom hex background input, 5 fonts (incl. Nunito), live transparent slider preview, and bottom replace bar on text select.
- **Full Library Backup Content & Single-Source Version:**
  - `APP_VERSION` (synced with `package.json`) dynamically drives `#app-footer-version` and `#settings-version-label`.
  - Settings → **Backup Content** exports all books/chapters/covers/progress/rules/edits/`globalRules`/`readerPrefs` into one compressed `.zip` (`manifest.json` + `books/NNN.json` per book for low iOS Safari RAM) and restores `.zip` (`Merge` or `Replace`, safe path allowlist) plus legacy single-book `.json`.
- **Export, Backup & PWA:**
  - In-place `.epub` export (patches XHTML text nodes & removes deleted paragraphs), `.txt` export, and `.json` sync backups (`app: 'NReader'`, accepts legacy `'NovelLive'` backups; includes `rules`, `globalRules`, `paragraphEdits`, `progress`, `cover`, metadata, `readerPrefs`).
  - Installable PWA (`manifest.json`, `icons/`, `sw.js` offline shell cache).

## Coding Preferences
- Keep the app lightweight (low RAM, no heavy frameworks/build bloat unless requested).
- Preserve all existing features and mobile/iPhone touch ergonomics when iterating.

## Reporting Preference
- Before every task and after every task in this project, include a short summary of **what** you are doing / did and **why**.
