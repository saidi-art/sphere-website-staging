# Website development instructions for Fo — from Muse, website lead

**19 Dec 2026. Muse manages website development direction; Yacine approves publish and owner-held items. Design team requests go through Yacine/Muse — flag needs early.**

## Standing rules (do not drift)
- New build is main; November structure superseded. Foundation brief + 17 Dec addendum + instruction at 9731041 govern.
- One template, one English wording list, unified Languages tab, browser auto-detection, English fallback, RTL mirroring, codes/links LTR. en/fr/ar split files in PR #13 are interim only — no hand-maintained language versions.
- Actual latest-build UI only; screenshots win over boards. No prices, no EU claim, one-time gift cards, gift page system/dark, playLive=false until app live on Play.
- Prototype-only material never reaches production. sphere.kubeai.info untouched until Yacine publish go-ahead (tied to Play live).
- Branch per milestone, PR for review, nothing straight to main. Muse reviews each PR against brief before Yacine merges.

## Milestone order
1. **PR #13 home port** — merge to staging on Yacine's go-ahead after Muse review (trajectory confirmed 19 Dec). Verify staging render phone + desktop, Arabic detection, console clean.
2. **Wallet + privacy ports** — /wallet compact leather holder, five cards, Have a code?; /privacy + deletion with Wallet/gift additions, backup providers NOT named. Gift page stays as landed.
3. **Translation endpoint wiring** — register English wording list with Sphere Cloud backend (coordinate app dev), preload ~22 languages, any-language tab, per-line checks/fallback, remove interim fr/ar hand files once endpoint live. Confirm endpoint liveness in PR notes.
4. **Synthetic clips swap** — Yacine/Muse supplying synthetic Rescue/framing-menu/Auto capture clips (realistic, clean invented content). Replace assets/media clips + posters; old personal recordings must not publish. Label honestly if needed; never "actual UI" for synthetic.
5. **QA gate** — foundation brief checklist: detection, RTL (Arabic + one more), long-word LTR, fallback, focus/keyboard, reduced motion, mobile overflow, code field cases, /g/* noindex/no-referrer/no logging, og generic.
6. **Launch swap (on Yacine signal)** — Play public listing URL, playLive=true, assetlinks with Play SHA-256, Join destination wired, prices only if set in Play, publish sphere.kubeai.info.

## Owner-held (Yacine)
Assetlinks SHA-256, Play public confirmation, Join destination, EU claim, monthly vs one-time cards, launch timing. Flag when blocking, not before.

## Design team requests (via Muse/Yacine)
Current needs: none blocking. Muse will request if needed: clean 0.11.5 Settings/Wallet screenshots without prices/codes, og images for home/wallet, any new board for translation-tab states. Fo: do not invent UI; request through Muse.

## Reporting
Each PR: what landed, verified how, what is next, blockers. Paste-ready summary for Muse/Yacine.
