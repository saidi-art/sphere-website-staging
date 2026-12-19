# PR #13 trajectory review — 19 Dec 2026

Fo's home-page port (saidi-art.github.io PR #13, branch sphere-home-port) reviewed against foundation brief.

## On trajectory
Five sections, real nav Home/Wallet/Privacy + Languages menu, Play internal-testing button + note, Join form kept, no price/plan name/public badge, noindex, prototype-only controls stripped, ?lang= wins, English fallback per line, no base64. This is the new build as main, November structure gone.

## Watch items (not blockers to merge for staging review)
1. en/fr/ar split wording files are an interim port of the prototype demo, NOT the final model. Final: one English master list registered with Sphere Cloud translation backend, translated once per language, any language in unified tab. Do not hand-maintain fr/ar or add per-language files as the offer. Translation endpoint wiring is the next milestone, as PR body states.
2. Clips in assets/media are the old personal-content recordings. Synthetic replacements are being worked on (Yacine, 19 Dec). Staging review only; do not publish to sphere.kubeai.info with these clips.
3. Next: wallet/ and privacy/ ports, Join destination, assetlinks fingerprint, QA gate (RTL, detection, fallback, focus, reduced motion).
