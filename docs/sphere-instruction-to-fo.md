# Instruction to Fo — adopt the new website as the main site

**From Yacine, via Muse — 18 Dec 2026. Draft for Yacine's approval before sending.**

Fo,

Adopt the new website as the main Sphere website. The build in `preview/index.html` in this repo (latest preview commit 674f995, plus the Play button update), specified by `docs/sphere-website-foundation-brief.md` including the 17 Dec addendum, is now the main site to build and ship — not a reference alongside the November staging structure. The old staging home ("Capture here, switch, drop there", ten screens, D1–D7 structure) is superseded; do not carry its structure, illustrated UI, EN/FR/ع links or empty cards into production. Text-free demos and the privacy/deletion copy carry over as the brief says.

## What "main" means in practice

- **Production build from the foundation brief + addendum**, branch per milestone, nothing straight to main — as you planned. First PR: five home sections (target Saturday evening Paris). Wallet after review. Gift page already landed on staging (PR #12) — keep it, it matches G1–G6.
- **One template, one English wording list, unified Languages tab**: browser language auto-detected and translated to first via brief/simple wording, any language selectable from the tab, English fallback per line, RTL mirroring, codes/links LTR. No French/Arabic versions. Arabic auto-detection tested successfully by Yacine on 18 Dec.
- **Actual UI only**: 4 minis, five-oval drop-down menu (pink day / emerald night), framing card (no sheet), compact leather Wallet holder, G1–G6 gift page, new compact Settings card. Boards from "Sphere UI final"; screenshots win over boards.
- **Play button**: set up linking internal testing https://play.google.com/apps/internaltest/4701441416348441022, noted as internal testing. The website publishes once the app is live on Play; then swap to the public listing (`app.scrollrsi.sphere`) and `playLive=true` so the gift-page Play button returns.
- **Defaults until Yacine decides otherwise**: no "Gemini via Vertex AI in the EU" claim, no Plus prices, gift cards one-time/no refill, gift page system theme/dark default.
- **Assets**: fresh S24 screenshots/recordings replace prototype clips before public launch; never show a real SPHR code or Plus prices. Prototype dev note/badge/state switcher must not reach production.
- **Owner-held**: assetlinks SHA-256, Play public confirmation, Join destination, launch timing. Flag blockers early; none were open at your last reply.

## Done when

Staging home is recognisably the new build (five sections, Wallet, Languages tab, Play button), QA gate in the foundation brief passes, and sphere.kubeai.info stays untouched until Yacine gives the publish go-ahead tied to the app going live on Play.

Please confirm you've read this, flag any blocker, and keep the Saturday-evening first PR target or tell Yacine the new timing.

— Yacine (draft via Muse)
