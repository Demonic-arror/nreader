# NReader — Project Handoff & Architecture Context

This project is a lightweight, universal, browser-based `.epub` and `.txt` novel reader and live editor built to run smoothly across Windows PC, Mac, Android, and iPhone with minimal RAM usage.

## Core Architecture (Single-File App: `index.html`)
- **Zero-backend, local-first:** Uses `JSZip` (CDN) for `.epub` parsing/repacking and `IndexedDB` (`NovelLiveDB_v1`, legacy DB name kept for backward compatibility; prefs key `novellive_prefs_v1`) with an in-memory fallback for storing imported novels, word rules, paragraph edits, and reading progress locally in the browser.
- **Sliding-Window Live Engine (`SlidingEngine`):**
  - Keeps original chapters untouched and applies `paragraphEdits` + `rules` non-destructively.
  - Opening or jumping to any chapter `N` (e.g., skipping from Ch 1 to Ch 10) processes **Chapter `N`** immediately and pre-caches **`N+1` and `N+2`** in the background.
  - Cached chapters are keyed by `rulesVersion` and per-chapter edit timestamps so revisiting unchanged chapters is instant.
- **Live Word Rules (`applyRulesToString`):**
  - Supports **multiple variations per rule** (`+ Variation`, stored in `rule.finds[]`, matched longest-first so full names match before shorter spellings).
  - Supports whole-word and match-case flags.
  - **Smart Guard:** Prevents double-replacement (e.g., changing `Nihit` -> `Nihit San` won't turn an existing `"Nihit san"` into `"Nihit san san"`).
  - Replaced words are wrapped in clickable spans (`data-rule-id`), so tapping any changed word opens that exact rule for editing—even when highlights are turned off.
- **Full Paragraph Editing:**
  - Distraction-free reading by default (pencil icons hidden).
  - **Edit Paragraphs: ON/OFF** toggle in Settings (`Aa`) enables tap-to-edit on any paragraph with a sticky banner and **Done** button.
  - Already-edited paragraphs (marked with a left accent border) can be tapped anytime to re-edit or reset to original.
- **Library View:**
  - Full-page bookshelf (`#library-view`) accessible from the top bar.
  - Supports importing multiple `.epub` / `.txt` files at once, searching by title/author, sorting (`recent`, `title`, `progress`, `chapters`), renaming title/author, and deleting novels.
- **Display & Settings (`Aa`):**
  - Themes: Light, Sepia, Dark + **lightweight custom hex background input** (e.g., `000` for pure black) that clears preset theme outlines and auto-adjusts surface, text, border, and accent contrast.
  - Fonts: Book Serif, Palatino, Clean Sans, **Nunito**, Monospace.
  - Font Size (`14px`–`28px`) and Line Height (`1.3`–`2.3`) sliders trigger a **transparent live preview** so the user sees the novel text behind the modal while adjusting.
  - Toggles for **Highlight replaced words** and **Bottom replace bar on text select** (docked at the bottom of the screen to avoid overlapping iOS Safari's native Copy/Look Up/Translate menu).
- **One-Pass Export & Cross-Device Backup:**
  - Exports updated `.epub` (patching original EPUB XHTML text nodes safely in-place, or generating a clean EPUB 3 from `.txt`), updated `.txt`, and lightweight `.json` sync backups (`app: 'NReader'`, still accepts legacy `'NovelLive'` backups on import; includes `rules`, `paragraphEdits`, `progress`, `readerPrefs`).

## Coding Preferences
- Keep the app lightweight (low RAM, no heavy frameworks/build bloat unless requested).
- Preserve all existing features and mobile/iPhone touch ergonomics when iterating.

## Reporting Preference
- Before every task and after every task in this project, include a short summary of **what** you are doing / did and **why**.
