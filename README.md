# NReader

**A lightweight, zero-backend, local-first `.epub` and `.txt` novel reader and live editor for PC, Mac, Android, and iPhone.**

**[Open Live App (Free PWA)](https://demonic-arror.github.io/nreader/)** · Created by **Demonic-arror** · Licensed under the [MIT License](LICENSE)

---

## Why NReader?

Machine-translated and web novels often have inconsistent character names, awkward phrasing, or unwanted filler paragraphs. **NReader** lets you fix them **live as you read**—without permanently modifying your original book files—and export a clean updated `.epub` or `.txt` whenever you're ready.

Everything runs locally in your browser with minimal RAM usage. **No accounts. No tracking. No ads. 100% free.**

---

## Complete Feature List

### Library Homepage (Poster Grid)
- **Bookshelf-first launch:** Opens straight to a clean portrait-cover grid (**3 columns on iPhone**, up to **6 columns on desktop**).
- **Search & sort:** Filter novels by **title, author, or genre**; sort by **Recent**, **A–Z**, **Progress**, or **Chapters**.
- **At-a-glance badges:** Top-right remaining chapters badge (or green **`DONE`** when finished), optional **`FULL`** tag for completed novels, and a bottom progress strip showing **`current / total`** chapters.
- **Quick actions menu (`⋮`):** Continue/Start Reading, Novel Details, **Update EPUB / TXT**, Change Cover, Edit Info, or Remove Novel.
- **Multi-file import:** Tap **Import** or drag and drop one or more `.epub` / `.txt` files right onto the Library page.
- **Quick resume pill:** Jump straight back into your last-read chapter with one tap.

### Novel Detail Page
- Opens when you tap any cover in the Library.
- Displays **centered cover art** (tap to change), title, author, multi-genre tags, status (`Ongoing` / `Completed` / `Hiatus`), chapter count, and format badge.
- **Three underline tabs:**
  - **`Info`** — reading progress bar, editable **description / synopsis**, and quick stats (Chapters, Word Rules, Edited Paras).
  - **`Chapters`** — scrollable chapter list marking `CURRENT` and `READ`, plus **`Update / Append Chapters (.epub / .txt)`**; tap any chapter to jump straight into reading.
  - **`Rules`** — preview of both **`THIS NOVEL`** and **`ALL NOVELS`** rules active on that book.
- **Sticky bottom action bar** (iPhone safe-area aware): **`Cover`** · **`Read` / `Continue Reading`** · **`Update`** · **`Edit Info`**.
- **Edit Novel Info modal:** Edit title, author, genre, status, and description/synopsis anytime.

### Automatic EPUB Covers & Custom Cover Picker
- **Automatic extraction on import:** Detects embedded covers using a 4-step fallback:
  1. EPUB 3 manifest `properties="cover-image"`
  2. EPUB 2 `<meta name="cover" content="...">`
  3. Cover XHTML page (`cover.xhtml`, `titlepage.xhtml`, or first spine item) containing `<img>` or `<svg><image>`
  4. Any image named `cover.*` inside the archive
- **Auto-backfill:** Existing imported EPUBs without a cover automatically extract theirs once on load (respects manual overrides).
- **Full metadata extraction:** Pulls `<dc:title>`, `<dc:creator>`, safely stripped `<dc:description>`, and multiple `<dc:subject>` genres.
- **Customizable covers (`Change Cover`):**
  - **No Background** — clean transparent minimal cover with dashed hairline outline
  - **Upload Image** — pick any photo from your phone or PC (auto-resized on-device via `<canvas>` to max `360×540` JPEG for low RAM and fast offline loading)
  - **Optional solid color swatches** — 6 muted reading-friendly presets
  - **Use EPUB Cover** — restore the original embedded cover with one tap

### Update & Append Chapters (Without Losing Progress or Rules)
- **Two smart update modes** (via Library **`⋮` → Update EPUB / TXT**, Novel Detail **`Update`**, or importing a duplicate title):
  - **Replace & Sync (Full File):** Replace a 10-chapter book with a 15-chapter version while keeping your **reading spot**, **`This Novel Only`** & **`All Novels`** rules, paragraph edits/deletions, cover, and metadata.
  - **Append New Chapters (Partial File):** Download only **Ch 11–15** and append them directly onto **Ch 1–10** without touching earlier chapters.
- **Chapter-fingerprint matching:** Matches chapters by title + opening paragraph text to remap reading progress and paragraph edits if a Prologue/Intro shifted chapter numbers, and skips overlapping duplicates automatically (e.g., downloading Ch 9–15 onto Ch 1–10 only adds Ch 11–15).
- **Copy Rules from Book:** Copy another novel's `This Novel Only` rules into the current novel from the Rules drawer (duplicates skipped).

### Quick Double-Tap Chapter Navigation & Chapter Titles
- **Double-tap anywhere on the reading screen** (touch on iPhone/Android or mouse double-click on PC) to slide up a floating bottom bar with **`← Previous`**, **`Jump`**, **`Next →`**, and the **current chapter name**.
- **Auto-hides after 3 seconds** (pauses while interacting with the bar or `Jump` picker; double-tap again to dismiss immediately; ignores buttons, links, active text selections, and **Edit Paragraphs** mode).
- **Chapter names everywhere:** Both the **`Jump` index dropdown** and the **bottom navigation bars** show clean **`Ch X — Chapter Name`** labels (with active word rules applied and duplicate `"Chapter X:"` prefixes removed).

### Exact Reading Progress Save & Resume
- Saves **chapter index**, **exact paragraph index**, and **scroll ratio** automatically while reading (debounced on scroll + immediate save on `visibilitychange`, `pagehide`, switching novels, or opening Library — reliable on iOS Safari).
- Reopening any novel lands right on the exact paragraph you left off, even after changing font size or switching devices.
- Library progress bars and sorting calculate true percentage across chapters and in-chapter scroll position.

### Sliding-Window Live Engine
- Keeps original chapters untouched and applies paragraph edits/deletions + word rules non-destructively.
- Opening or jumping to Chapter `N` processes **Chapter `N` immediately** and pre-caches **`N+1` and `N+2`** in the background.
- Cache keys track both per-novel `rulesVersion`, library-wide `globalRulesVersion`, and per-chapter edit timestamps so revisiting unchanged chapters is instant.

### Live Word Rules (`This Novel Only` / `All Novels`)
- **Multiple variations per rule (`+ Variation`):** Match multiple spellings/forms (matched longest-first) and replace them all at once.
- **Whole word & Match case** flags.
- **Smart Guard:** Prevents double-replacement (e.g., changing `Nihit` → `Nihit San` won't turn an existing `"Nihit san"` into `"Nihit san san"`).
- **Clickable replaced words:** Tap any replaced word while reading to edit that exact rule—even when highlights are turned off.
- **Scope toggle switch (`This Novel Only` ↔ `All Novels`):**
  - **OFF (`This Novel Only`):** Applies only to the current novel.
  - **ON (`All Novels`):** Applies across every novel in your library (stored separately in `nreader_global_rules_v1` and merged automatically, with per-novel rules taking priority).
  - Switch any existing rule between scopes anytime; badges clearly mark **`THIS NOVEL`** vs **`ALL NOVELS`**.

### Full Paragraph Editing & Non-Destructive Delete
- Clean, distraction-free reading by default (edit icons hidden).
- Toggle **Edit Paragraphs: ON/OFF** in Settings (gear icon) to tap any paragraph to rewrite or remove it.
- **Delete Paragraph:** Non-destructive red **`Delete`** button inside the paragraph editor:
  - Hidden completely while reading cleanly (no blank gap).
  - Shows a compact **`Paragraph X deleted` + `Restore`** placeholder while **Edit Paragraphs: ON** so you can undo anytime.
  - Omitted cleanly on `.epub` and `.txt` export.
- Already-edited paragraphs (marked with a subtle left accent border) can be tapped anytime to edit or reset to original.

### Themes, Typography & Mobile Ergonomics
- **Settings gear icon** in both Library and Reader top bars.
- **Context-aware Settings:** Shows only display/theme options on Library & Detail screens; shows **Edit Novel** tools when reading.
- **iOS modal scroll & touch lock:** Prevents accidentally scrolling or tapping background novels/banners while Settings or any modal/drawer is open (`body.modal-open`, `pointer-events: none`, backdrop `touchmove` lock, `overscroll-behavior: contain`, `max-h-[85dvh]`, safe-area padding).
- **Themes:** Light, Sepia, Dark, plus **custom hex background input** (e.g. `000` for pure black) with automatic surface, text, border, and accent contrast.
- **Fonts:** Book Serif, Palatino, Clean Sans, Nunito, Monospace.
- **Live slider preview:** Font Size (`14px`–`28px`) and Line Height (`1.3`–`2.3`) fade the modal temporarily so you can see the novel text behind it while adjusting.
- **Bottom replace bar on text select:** Docked at the bottom to avoid overlapping iOS Safari's native Copy / Look Up / Translate menu.
- **Keyboard shortcuts:** Left/Right arrow keys navigate chapters while reading; `Escape` closes Settings.

### Export, Cross-Device Backup & Offline PWA
- **Download Updated `.EPUB`:** Patches original EPUB XHTML text nodes safely in-place (preserving structure and removing deleted paragraphs), or builds a clean EPUB 3 from `.txt`.
- **Download Updated `.TXT`:** Clean plain UTF-8 export with all rules, paragraph edits, and deletions applied.
- **Backup Content (Full Library Transfer — Settings):** Export your **entire library** (every book, all chapters, covers, progress, `This Novel Only` & `All Novels` rules, paragraph edits/deletions, and display settings) as one compressed `.zip` file to move seamlessly between **iOS, Android, and PC**. Restore with **`Merge with Library`** *(default)* or **`Replace Whole Library`** — also supports legacy single-book `.json` backups.
- **Sync Backup (`.JSON`):** Move per-novel `rules`, library-wide `globalRules`, `paragraphEdits` (including deletions), `progress`, `cover`, metadata (`genre`, `status`, `description`), and `readerPrefs` between PC, Mac, Android, and iPhone. Backward-compatible with legacy `NovelLive` backup files.
- **Installable PWA:** Includes `manifest.json`, icons (`180`, `192`, `512`), iOS standalone meta tags, and a lightweight Service Worker (`sw.js`) for offline shell caching on HTTPS / `localhost`.

---

## Run Locally

Open `index.html` directly in Chrome/Safari, or serve the folder locally:

```bash
python -m http.server 8000
```

Or with Node:

```bash
npm run dev
```

Then visit `http://localhost:8000` (or `http://<your-PC-IP>:8000` on the same Wi-Fi).

---

## Install as an App ($0 Free — All Platforms)

### Web / PWA (iPhone, Android, Windows, Mac)
Open **[https://demonic-arror.github.io/nreader/](https://demonic-arror.github.io/nreader/)** (or `localhost` when running locally):
- **iPhone / iPad (Safari):** **Share** → **Add to Home Screen** → **Add** *(100% free & offline)*
- **Android (Chrome / Edge):** **⋮ Menu** → **Install app** (or **Add to Home screen**)
- **Windows / Mac (Chrome / Edge):** Click the **Install** icon in the address bar

### Direct Installers (GitHub Releases — $0)
- **Android (`NReader-android.apk`):** Built automatically via **Capacitor** in [GitHub Actions](.github/workflows/build-android.yml) — download from [Releases](https://github.com/Demonic-arror/nreader/releases).
- **Windows PC (`NReader-windows-setup.exe`):** Built automatically via **Tauri v2** in [GitHub Actions](.github/workflows/build-windows.yml) — lightweight WebView2 installer, download from [Releases](https://github.com/Demonic-arror/nreader/releases).

---

## Project Structure

```text
nreader/
├── index.html        # Complete single-file reader, library, editor & parsers
├── manifest.json     # PWA manifest (standalone mode, icons, theme)
├── sw.js             # Lightweight Service Worker for offline caching
├── icons/            # App icons (180×180, 192×192, 512×512)
├── package.json      # Project metadata & local dev script
├── AGENTS.md         # Architecture context for AI coding assistants
├── CONTRIBUTING.md   # Contribution guidelines
├── SECURITY.md       # Privacy & vulnerability reporting policy
└── LICENSE           # MIT License
```

---

## Privacy & Security

- Zero backend, zero analytics, zero external telemetry.
- All imported books, covers, rules, edits, and progress stay strictly inside your browser's `IndexedDB` (`NovelLiveDB_v1`, legacy key kept for compatibility) and `localStorage` (`novellive_prefs_v1`, `nreader_global_rules_v1`).
- Imported `.epub` descriptions are stripped of HTML tags safely via `DOMParser`, and uploaded/extracted cover images are decoded and re-encoded via `<canvas>` to JPEG.
- External resources: **None!** Tailwind CSS (`v3.4.17`), `JSZip` (`v3.10.1`), and `Nunito` font are all bundled locally inside `vendor/` so NReader runs **100% offline** with zero third-party network requests.

See [SECURITY.md](SECURITY.md) for reporting security issues.

---

## Contributing

Pull requests and issue reports are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).

---

**Made by [Demonic-arror](https://github.com/Demonic-arror)**
