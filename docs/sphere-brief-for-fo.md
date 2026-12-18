# Brief for Fo — website dev, after design team's return (17 Dec 2026)

Fo — you reviewed the foundation brief and forwarded an updated version to the design team; their return is summarised and answered below. You had not yet received a copy of that return, so this is it, plus what to do next. Source brief: `docs/sphere-website-foundation-brief.md` at commit f19e28e, including the 17 Dec addendum (UI finalised, 0.11.5 through Play).

## Design team's return, in short

They have read your note, the foundation brief and the 0.11.5 updates doc. The new direction is clear and they will work within it. Before the note goes wider, three problems to fix and four decisions for Yacine.

## Problems — fixed or answered

1. **The new build wasn't in the repo.** Correct: `main` had the brief, site files were still November staging, other branches 23–24 Nov. **Now fixed:** the approved prototype build is exported into this repo at `preview/index.html` (single self-contained file, recordings inlined — private review only, clips still show real content and must be replaced by fresh S24 assets before anything public). Design team can now check side by side against the actual build. Production build should be rebuilt properly from the brief, not shipped from this export.
2. **Placeholder link.** The 16 Dec updates doc is in Drive: https://drive.google.com/file/d/1-oW2xs4-mxfSSjsdadUwV0_GglTAlAZK/view — use that in the forwarding note, no placeholder.
3. **Board attribution.** Compact holder boards W1–W6 and gift-page renders G1–G6 came from app design work in Drive folder "Sphere UI final", not the website design team. Their work was the now-superseded Wallet fan, brass gift page and text-free demos. Side-by-side checks take boards from "Sphere UI final". Card artwork still matches and stays.

## Decisions — Yacine's, with safe defaults until he answers

1. **"Gemini via Vertex AI in the EU."** Design team's 12 Dec Sphere Cloud files said Gemini runs "global", not EU-pinned; their privacy copy said "may be processed outside your country". The 0.11.5 brief says EU. **Default until Yacine/app dev confirms region: do not publish the EU claim.** Use the weaker true line. A false privacy claim is worse than a vague one.
2. **Play listing public?** 0.11.5 "updated through Play" may be a testing track. **Default: keep `playLive = false`** and the "not on Google Play yet / keep this code" state until Yacine confirms public listing. Gift-page spec showing Play button always assumes public.
3. **Dark or light gift page?** Foundation brief: one light warm identity. Gift spec: dark default following system. **Recommended reconciliation:** home/Wallet light warm identity; gift page follows visitor system (dark default) as a standalone landing page, using same tokens (ground #101013/#F9F6F0, brass, plan green). Yacine to confirm; build gift page theme-switchable either way.
4. **One-time or monthly gift cards?** Already flagged. **Default: one-time, no refill**, quiet re-mint of never-given expired card. Do not publish "a month" until Yacine confirms.

## Superseded — mark it so it doesn't creep back

Design team offers to mark superseded on 17 Dec: their Wallet fan/brass gift page, 12 Dec package and brief-2 notes, French/Arabic framing reworded to "right-to-left languages". **Accept that offer.** Still valid: text-free D1–D7 demos; mirrored RTL set works for any RTL language.

## What Fo does next

- Forward this brief + foundation brief link + preview location to design team; replace placeholder link.
- Build production from foundation brief + addendum, not November staging structure.
- Coordinate: translation endpoint/preload, Join destination, assetlinks signing SHA-256 (owner), Play public confirmation, Gemini region confirmation.
- Keep defaults above until Yacine answers the four decisions; flag in code/copy where a default was used.
- Fresh S24 screenshots/recordings now unblocked (UI finalised); current prototype clips are private-review only.

— Muse, for Yacine

## Update 18 Dec evening
- Arabic auto-detection tested successfully by Yacine.
- Play: still internal testing. Button set up linking https://play.google.com/apps/internaltest/4701441416348441022 ; website publishes once app is live on Play, then swap to public listing (app.scrollrsi.sphere) and playLive=true.
- Prototype preview updated (674f995): compact holder, G1-G6 gift page, 0.11.5 Settings card.
