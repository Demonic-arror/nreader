# NReader — Your Books, Your Rules.

A lightweight, zero-backend, local-first ebook reader. No accounts. No tracking. No ads. No subscriptions. 100% free.

**[Open Web App](https://demonic-arror.github.io/nreader/)** · **[Download APK / Windows EXE](https://github.com/Demonic-arror/nreader/releases)** · **[GitHub](https://github.com/Demonic-arror/nreader)** · MIT License

---

## Screenshots

<table>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/library-home.jpg" width="220" alt="Library Home with custom sections, poster covers, and unread badges" /><br />
      <sub><strong>Library Home</strong><br />Custom sections, swipeable tabs, poster covers, unread badges</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/library-menu.jpg" width="220" alt="Quick cover menu" /><br />
      <sub><strong>Quick Cover Menu (<code>⋮</code>)</strong><br />Read, details, move section, update, cover, edit, remove</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/novel-chapters.jpg" width="220" alt="Novel Detail and Chapters list" /><br />
      <sub><strong>Novel Detail &amp; Chapters</strong><br /><code>VOLUME 1</code> headers, <code>Go #</code> jump, Update / Append</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/live-word-rules.jpg" width="220" alt="Live Word Rules editor" /><br />
      <sub><strong>Live Word Rules</strong><br /><code>Lao Lu / Lu Jin / Old Lu → Gu Chen</code>, Smart Guard</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/settings.jpg" width="220" alt="Compact Settings and Backup sheet" /><br />
      <sub><strong>Compact Settings &amp; Backup</strong><br /><code>Display</code> / <code>Editing</code> tabs, <code>Font Type</code>, <code>.zip</code> backup</sub>
    </td>
    <td align="center" valign="top">&nbsp;</td>
  </tr>
</table>

---

## Why NReader?

If you read webnovels or MTLs, you know the pain: one character has four different translated names, a bad phrase shows up 200 times, filler paragraphs break the flow, or you finish chapter 800 and download a fresh file that wipes your spot.

I built **NReader** to fix all of that right while you're reading. Your original chapters stay untouched underneath, rules and edits apply live on top, and everything lives locally on your phone or PC. No server to pay for, no login wall, no cloud syncing surprises.

---

## Key Features

### Library & Organization
- **Poster-cover bookshelf:** Opens straight to your library (3 columns on mobile, up to 6 on desktop) with search (title, author, genre), sorting (recent, title, progress, chapters), unread counts, `FULL` / `DONE` tags, and drag-and-drop multi-file `.epub` / `.txt` import.
- **Custom sections:** Organize novels into your own named tabs and swipe left/right between them. The default `All` tab acts as an exclusive bucket for uncategorized books, so sorted novels stay neatly in their own section.
- **Customizable heading:** Tap the library heading (defaults to `NReader`) to rename it to whatever you like.
- **Quick cover menu (`⋮`):** Jump into reading, open details, move between sections, update/append chapters, change cover, edit info, or remove a novel.

### Reading & Navigation
- **Double-tap quick-nav:** Double-tap anywhere while reading (touch or mouse) to bring up the bottom chapter bar and the floating **top-right `Home` pill** (safe-area aware). Auto-hides after 3 seconds and pauses while you interact with it.
- **Exact progress resume:** Remembers your chapter, paragraph, and scroll position (flushed on scroll debounce plus `visibilitychange` / `pagehide`), so closing Safari or switching apps doesn't throw you back to the top.
- **Smart chapter cleanup & volume dividers:** Cleans up noisy labels (`Ch X — Name`) and keeps volume divider headers organized inside the chapter list and dropdown.
- **Windowed chapter index + full quick-jump:** Chapter lists render a fast `[N-20..N+30]` window with a `Go to #` jump input. The quick-jump `<select>` stays full-length and updates in place on chapter turns (no full DOM rebuild), while the double-tap picker stays lazy until opened.
- **Compact Settings sheet:** Splits into **`Display`** and **`Editing`** tabs when reading, and keeps **`Backup Content`** on Home. Pick **Light**, **Sepia**, **Dark**, or any **custom hex background**, 5 bundled **Font Type** options (Book Serif, Palatino, Clean Sans, Nunito, Monospace), font size (`14px`–`28px`), and line height (`1.3`–`2.3`) with live transparent preview.

### Live Word Rules
- **Multi-variation matching (`+ Variation`):** Catch alternate spellings (`Lao Lu`, `Lu Jin`, `Old Lu`) and replace them with one rule, matched longest-first.
- **Whole word & Match case** toggles.
- **Smart Guard:** Stops double-replacements so `Nihit → Nihit San` won't turn an existing `Nihit san` into `Nihit san san`.
- **Two scopes:** Keep a rule on **`This Novel Only`** or flip it to **`All Novels`** to share it across your whole library. Per-novel rules take priority.
- **Copy from Book:** Pull another novel's rules straight into the current book (duplicates skipped).
- **Tap to edit:** Replaced words stay clickable even when highlights are off. Select text while reading to open the bottom replace bar without fighting iOS Safari's native Copy menu.

### Non-Destructive Paragraph Editing
- Clean reading by default—no cluttered edit icons.
- Turn on **`Edit Paragraphs`** in Settings → `Editing` to tap any paragraph and rewrite, reset, or delete it.
- Deleted paragraphs disappear completely during normal reading (no awkward empty gap) and show a compact restore row while editing is on.

### Covers & Metadata
- **Auto EPUB covers & metadata:** Pulls embedded covers, author, synopsis (`<dc:description>` stripped safely via `DOMParser`), and multi-genre `<dc:subject>` tags on import.
- **Custom covers:** Pick **No Background**, **Upload Image** (resized on-device to max `360×540` JPEG), or one of 6 solid color swatches.
- **Safe deletion warning:** Original EPUB buffers aren't kept in storage to save RAM and disk. If you remove or replace a cover that originally came from an EPUB (`origin === 'epub'`), NReader warns you first that it will be permanently deleted. *(Custom/color covers remove without nagging.)*

### Update / Append Without Losing Progress
- Replace a book with a newer full file or append a partial file containing only new chapters.
- Matches chapters by title + a compact 8-char opening-paragraph hash (`leadHash`), remapping reading progress and paragraph edits if a prologue shifted chapter numbers, and skipping overlapping duplicates automatically.
- Compatible with older `v1.5.0` books still holding full opening text—they shrink automatically on next save.

### Export & Full Library Backup
- **`.epub` export:** Rebuilds a clean EPUB 3 containing your current cover, metadata, applied word rules, paragraph edits, and deletions. *(Honest note: because raw EPUB files aren't stored after import, original inline EPUB images, custom CSS, and footnotes aren't carried over into rebuilt exports.)*
- **`.txt` export:** Plain UTF-8 text with all rules, edits, and deletions applied.
- **Full `.zip` Backup Content:** Export your whole library—books, chapters, covers, progress, rules, edits, sections, and display settings—into one compressed `.zip` (per-book JSON inside to stay light on iOS Safari). Restore with **`Merge`** or **`Replace`**, or import legacy single-book `.json` backups.

---

## Scale & Performance Benchmark (`v1.5.1`)

Built for big webnovel libraries, not just 20-chapter short stories.

**Test scenario:** `30` novels × `3,000` chapters × `50` paragraphs × `1,000` words = **`90,000` chapters / `90M` words / `~540 MB` raw text**.

| Metric | `v1.5.1` Value | Notes |
|---|---|---|
| Web PWA shell (raw) | **`0.55 MB`** (`575,915 B`) | Exact total of app files & bundled `vendor/` |
| Web PWA shell (gzip) | **`~0.17 MB`** | Zero external CDN calls |
| Android APK | **`3.77 MB`** (`3,951,532 B`) | Exact release asset size |
| Windows EXE | **`1.92 MB`** (`2,012,827 B`) | Exact release asset size (WebView2 installer) |
| Idle runtime RAM (*est.*) | **~30–60 MB** | Lazy `v2` IndexedDB keeps only slim metadata + active chapter window |
| On-disk library size (*est.*) | **~550–700 MB** | Raw text + slim `chapterMeta` (`leadHash`) + covers; no raw EPUB blobs |
| Cold boot to Library (*est.*) | **~0.2–0.6 s** | Reads slim `books` store only—zero chapter text loaded at startup |
| Chapter turn `N → N+1` (*est.*) | **~5–25 ms** | Sliding window (`N+1`/`N+2` cached), in-place quick-jump patch |

**iOS Safari & storage notes:**
- Browsers on iPhone/iPad can evict IndexedDB data if storage runs very low or a site goes unused for a long time (installing to Home Screen helps, though it's still good practice not to treat a browser as your only copy).
- Use **Settings → Backup Content** to keep a periodic `.zip` backup—export reads one book at a time and restoring writes sequentially.

---

## Get It Free (All Platforms)

### Web / PWA (iPhone, Android, Windows, Mac)
Open **[https://demonic-arror.github.io/nreader/](https://demonic-arror.github.io/nreader/)** and install it locally:
- **iPhone / iPad (Safari):** **Share** → **Add to Home Screen** → **Add**
- **Android (Chrome / Edge):** **⋮ Menu** → **Install app** (or **Add to Home screen**)
- **Windows / Mac (Chrome / Edge):** Click the **Install** icon in the address bar

### Direct Installers (GitHub Releases)
- **Android (`NReader-android.apk`):** Built via Capacitor in [`.github/workflows/build-android.yml`](.github/workflows/build-android.yml) — grab the latest from [Releases](https://github.com/Demonic-arror/nreader/releases).
- **Windows PC (`NReader-windows-setup.exe`):** Built via Tauri v2 in [`.github/workflows/build-windows.yml`](.github/workflows/build-windows.yml) — grab the latest from [Releases](https://github.com/Demonic-arror/nreader/releases).

### Run Locally
Open `index.html` directly, or serve the folder locally:

```bash
python -m http.server 8000
```

Or with Node:

```bash
npm run dev
```

Then visit `http://localhost:8000`.

---

## Project Structure

```text
nreader/
├── index.html          # Single-file reader, library, live editor & parsers
├── manifest.json       # PWA manifest (standalone mode, icons, theme)
├── sw.js               # Service Worker for offline shell caching
├── icons/              # App icons (180×180, 192×192, 512×512)
├── vendor/             # Offline bundled deps (tailwind.css, jszip.min.js, nunito.css, nunito-400.woff2)
├── docs/screenshots/   # Real app screenshots used in this README
├── package.json        # Version metadata & local dev script
├── AGENTS.md           # Project context & architecture notes
├── CONTRIBUTING.md     # Contribution guidelines
├── SECURITY.md         # Privacy & security reporting policy
└── LICENSE             # MIT License
```

---

## Privacy & Data

- Zero backend, zero analytics, zero ads, zero telemetry.
- Everything stays in your browser's **`IndexedDB`** (`NovelLiveDB_v1`, schema `v2` — legacy DB name kept so existing libraries upgrade cleanly) and **`localStorage`** (`novellive_prefs_v1`, `nreader_global_rules_v1`, `nreader_sections_v1`).
- Tailwind CSS (`v3.4.17`), `JSZip` (`v3.10.1`), and the `Nunito` variable font (`nunito-400.woff2`, weights `400–700`) are bundled locally in `vendor/`—zero external requests.
- EPUB descriptions are stripped safely via `DOMParser`, and covers are re-encoded on-device via `<canvas>` to JPEG.

See [SECURITY.md](SECURITY.md) for reporting vulnerabilities.

---

## Feedback & Contributing

Bug reports, feature ideas, and pull requests are welcome on [GitHub Issues](https://github.com/Demonic-arror/nreader/issues). See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

## Free & Open Source (License)

Released under the [MIT License](LICENSE). Use it, fork it, tweak it, share it.

---

**NReader — Read it. Edit it. Organize it. Make it yours.**
