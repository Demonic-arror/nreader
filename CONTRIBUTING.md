# Contributing to NReader

Thank you for checking out **NReader**! Contributions, bug reports, and feature ideas are welcome.

## Guiding Principles
- Keep **NReader** lightweight, fast, and low-RAM (no heavy frameworks or unnecessary build steps).
- Keep the app **local-first and privacy-respecting** (no tracking, no forced accounts, no server uploads of user books).
- Preserve **mobile / iPhone Safari ergonomics** (safe areas, touch targets, modal scroll lock, bottom replace bar).
- Preserve backward compatibility with existing `IndexedDB` data (`NovelLiveDB_v1`), prefs (`novellive_prefs_v1`), and `.json` backups.

## Reporting Issues
Open an issue on [GitHub Issues](https://github.com/Demonic-arror/nreader/issues) with:
- Your device and browser (e.g., iPhone Safari, Android Chrome, Windows Edge)
- Steps to reproduce
- Screenshots if it's a visual or touch bug (avoid sharing copyrighted `.epub` files)

## Submitting Changes
1. Fork the repository and create a feature branch.
2. Make focused changes following the existing single-file style in `index.html`.
3. Test locally (`python -m http.server 8000` or `npm run dev`) across desktop and mobile viewport sizes.
4. Bump `CACHE_NAME` in `sw.js` if you change `index.html`, `manifest.json`, or icons.
5. Open a pull request describing what changed and why.

## License
By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
