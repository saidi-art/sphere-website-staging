# Sphere website — updates brief for new on-board
22 Dec 2026, Muse website lead. Staging only, nothing live until Yacine confirms.

## Current build
- Repo saidi-art/saidi-art.github.io, main a8fe13b (PR #25, 22 Dec)
- Preview https://kubeai.info/sphere-staging/
- sphere-website-staging repo = briefs/docs only. sphere-website = old November site.
- Live sphere.kubeai.info untouched (old site).

## Done on staging
- Product home 0.11.5: five sections, actual UI, Wallet compact holder + five cards, Play "Coming soon" no link (internal-testing link removed), Join hidden until destination decided.
- 21 languages static translation, independent of app: detection, unified Languages menu, English fallback, RTL ar/he/fa/ur. Gift page included.
- Gift /g/<code> + missing-code, playLive=false. Real paths render via 404 fallback on GitHub Pages (404 status); true 200 needs Cloudflare Pages/Netlify/Vercel rewrite at launch hosting.
- Privacy (Cloud, gifts, Website privacy, no EU claim) + deletion pages.
- assetlinks.json prepared with Play SHA-256, moves to domain root at launch.
- Synthetic realistic clips (Rescue/framing/Auto) sent to Yacine for approval; staging clips still old recordings, never publish those.

## Awaiting Yacine
Pricing, legal identity/lawful bases/age, Join destination/retention, EU claim, monthly vs one-time gift cards, clips approval, Play public signal, hosting choice for 200 gift links.

## Left before live
Clips swap, QA gate (console glance), remaining languages toward 72 if wanted, launch swap: Play public URL + playLive, remove noindex, assetlinks at root, move to sphere.kubeai.info.
