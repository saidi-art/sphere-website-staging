# Fo instructions — website translation, independent of the app

20 Dec 2026, Muse website lead. Correction to milestone 3: Sphere website is independent of the app. No Sphere Cloud endpoint, no app-dev dependency. uitext findings filed, not used.

## Architecture: build-time static translation
1. One English master wording file in website repo: every string all pages (home, wallet, gift, privacy, deletion, controls, aria, captions, placeholders). Short simple wording.
2. Translation generated at build time once per language (Muse produces/checks files), committed as static lang files, CDN-served. No runtime backend, no auth/CORS/abuse surface, no user data sent anywhere.
3. Per-line checks: placeholders intact, right script, sensible length, not still English. Failed/missing line = English fallback.
4. Client: browser detection first, manual choice stored, ?lang= wins, unified Languages tab listing languages in own names, RTL ar/he/fa/ur, codes/links LTR.
5. Wording change: update English master, regenerate changed lines, PR diff reviewed by Muse.

## Fo tasks
- Extract/consolidate English master from current en/fr/ar interim files; keep fr/ar as first static files.
- Generic loader: load lang file by detected/chosen code, fallback English per line, no hard-coded language list in logic (manifest file).
- Languages menu from manifest, own-name labels.
- QA: long-word LTR, Arabic + Hebrew RTL, fallback simulation, console clean on home (close open item), privacy title fix, Wallet sample-code label.
- Branch/PR, Muse review before merge.

## Muse tasks
- Produce checked static translations in batches (top ~22 first, then rest toward 72), hand files to Fo via repo.
- Legal: English-prevails note stays.

Standing rules unchanged. Next after this: synthetic clips, QA gate, launch prep.
