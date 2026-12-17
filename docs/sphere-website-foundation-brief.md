# Sphere website — foundation brief for design and dev teams

**From Yacine, via Muse — 16 Dec 2026. First introduction to the new build. Please read this before continuing work on staging.**

## 1. Why you are receiving this

Yacine has asked me to bring everyone onto the same page. You have been working on the website on your side; in parallel, at Yacine's request, I rebuilt the site as a working prototype after he found the final staging disappointing on 13 Dec, a couple of days from the launch he was then planning. He has approved that prototype direction — his words were "Superb work! The best website version by far" and "Fantastic!" — and asked me to brief both the website design team and the website dev team on the new foundation and trajectory, so we stop building two different sites.

This brief is that introduction. It explains what the new build is, why it is built the way it is, what is already decided, what is still open, and what I need from each team. The companion document, the dev handoff, carries the exact specs, QA gate and open decisions; this brief is the story and the reasoning behind them.

Nothing here replaces Yacine's decisions. Where a decision is still his, this brief says so plainly and gives a recommended default so work does not block.

## 2. What Sphere is, in one paragraph

Sphere is an Android app by KubeAI. A small sphere floats over other apps. Double-tap it for an instant screenshot; drag it and it auto-scrolls hands-free, stitching a long screenshot and reading the words as it goes (REC / Rescue). Captures become clean, titled text files in project folders on the phone (`Download/Sphere`), ready to hand to any chatbot. On top of capture sit Projects, Framing (Sphere drafts the message that goes with a capture; the user edits, then Accept & Copy or Share), Sorting (captures filed into the right project), and optional Sphere Cloud features (Framing, Sorting, Cloud Reading), each asking consent first, each switchable off, nothing leaving the phone before a yes. An account is required to capture. The website's job is to explain that simply, show the real product, and get people onto the Join list — in their own language.

## 3. What happened to staging, and what we kept

On 13 Dec I reviewed staging (`kubeai.info/sphere-staging/`) live, at Yacine's request. It was not launch-ready: Arabic home and About rendered blank and trapped visitors, Cloud and Languages were empty cards, an internal note was visible in Sorting, the interactive phone showed no content or feedback, the hero had no subheading or call to action, some French controls were still in English, and About largely duplicated the home page. By 15 Dec staging had moved — Wallet in the English nav, a Join form at the foot — but it was still not the approved build: separate EN/FR/ع links, French nav without Wallet, illustrated UI instead of the actual product, internal notes and empty cards still visible.

The decision, approved by Yacine, is **rebuild the presentation layer only**. Keep: the copy voice ("Capture here. Drop it there."), the Framing demo idea, the privacy and account-deletion pages (the clearest pages on staging), text-free demos and captions. Kill: the ten-screen structure, the duplicate About page, the black-to-white flip, empty cards, internal notes, and any illustrated stand-ins for Sphere's real UI.

Please do not keep iterating the old staging structure in parallel. Build from the prototype and this brief; if something here conflicts with an earlier brief, this brief and the handoff win, and anything still unclear goes to Yacine, not to a guess.

## 4. The new foundation: five home sections + Wallet

One light, warm identity throughout — cream paper, ink text, the sphere itself as the single accent. Slim header. No price on the page and no Google Play badge until Yacine decides otherwise (see §10).

1. **Hero** — "Sphere for Android", "Capture here. Drop it there.", a plain subheading, the Join form in the first screen, and a readable phone showing real capture content with the sphere and its actual popups. The first screen must say what Sphere is, show it working, and offer the next step. No clock, no cartoon desk, no abstract grey lines.
2. **Capture** — REC + Rescue. Headline in the prototype: "Whole threads, read at scroll speed." The fast scroll is the story: Sphere OCRs entire threads at scroll speed. Actual recordings sit in phone frames, muted, autoplaying in view, tap to pause, respecting reduced motion.
3. **Projects + Sorting** — folder tree, filing that the user can confirm, autonomous sorting as an option, never a surprise.
4. **Framing** — the working framing card with its ladder (Brief → Standard → Detailed → Comprehensive), Accept & Copy, copied confirmation.
5. **Cloud optional + Languages + Join** — filled Phone vs Sphere Cloud cards (never empty cards), the account-required line stated honestly, Languages explained as in §6, Join again.

Plus, added 15 Dec: **Wallet** in the main navigation (`/wallet`) and the friend's page (`/g/<code>`), §8 below.

Simplicity is a feature, not a lack of content. Yacine's praise for the prototype was specifically that it is "much simpler and straight to the point" with colours matching Sphere's style. Every section earns its place; detail belongs on privacy/deletion pages, not stacked onto the home page.

## 5. Actual UI, not replicas — the fidelity rule

This is the rule Yacine cares about most, and where the first attempts (mine included) went wrong. He spent months designing and refining Sphere's signature surfaces. Replicas and older design boards are not good enough when the latest build exists.

**Source-of-truth ranking:** latest-build screenshots and recordings first, then current design boards for exact sizes/colours/icons, then older boards. Where they disagree, the newest actual build wins. Check modified dates and version labels; do not trust folder order or file names. If you cannot find a current source for a surface, say so — do not quietly invent it.

The surfaces, as corrected by Yacine against the latest build:

- **4 minis popup.** After a capture, four small glossy oval minis arc around the sphere: Image, Text (selected, white ring), Open, Share. Day: peach/pink ovals around a glossy cyan sphere with a serif initial and pale glow. Night desk: brass ovals, emerald sphere with gold ring. Not turquoise, no folder mini in this popup — both were my early errors from older boards.
- **Sphere drop-down menu.** Tapping the sphere opens five ovals: small white sliders, large pink capture oval (emerald at night), green REC oval with red dot, small white ×, gold double-chevron auto-scroll oval. This was missing entirely from early versions; it is a signature surface and must be present and recognisable.
- **Framing card — and no framing sheet.** The sheet was replaced in the latest build. The only framing UI is the card: "Filed in [project]", message, full-width black Accept & Copy pill, pink glossy − / + / ↻ ovals, level pips and name. Do not build sheet states, "Frame it" pills, or "What's being sent" rows, however good they look on older boards.
- **Settings (home) page** is the only other Sphere UI shown: cream, theme pills (Day / Night desk / Phone), Preferences and Sphere Cloud cards with orange toggles, Languages row, dark-green Free/Plus card, Account card. Recreate it faithfully, with a generic example email, never Yacine's.
- **Capture bar.** The black rounded bar from the recordings: teal dot, "Rescue chat" / "Auto capture", "auto-scrolling", Cancel, white Done pill.
- **Wallet case and cards** (§8): artwork copied exactly from the design team's boards, live HTML not images, so card words translate with the site.

Captions should mark these as actual Sphere UI. Before presenting any recreated surface, screenshot it beside its source capture at the same size; shape, colour and spacing drift that is invisible alone shows up at once side by side.

**Recordings.** Yacine supplied actual recordings showcasing fast-scroll OCR. They are in the prototype for private review. Two treatments were tried and rejected: blurring the whole frame to hide his real email/research content ("the blur doesn't look good") and an old-website clip ("redundant"). Fresh recordings and screenshots will be made once the final UI is coherent with the app — additional website changes are still being made, so do not chase recordings and do not publish the current clips as-is. When fresh assets arrive, keep them at the speed that demonstrates the feature; speed is the point. Inspect every recording frame by frame for personal content before placing it, and flag what you find.

**Prices and private values.** Anything seen in a screenshot — prices, account details, allowances — is prototype-only until Yacine confirms it is final. Keep it out of anything public until then.

## 6. Languages: one unified Languages tab, auto-detection first

This is the biggest trajectory change, and the one most likely to be built wrong from older briefs, so please read it carefully.

**We have moved from French/Arabic to one unified Languages model.** There are no separate French and Arabic website versions to build or maintain, no EN/FR/ع link trio, and no three-language switcher as the offer. Any brief, board or message that frames the site as English/French/Arabic is superseded — including, Yacine notes, some design-team material, because the design team has not been kept as up to date on this as the app team. French and Arabic are simply two languages among many, tucked inside the one Languages menu like the rest.

**How it works for the visitor:**

1. **Auto-detection first.** The site detects the browser's language and translates to it. Most visitors should never need to touch a switcher; the page simply arrives in their language, the way the app follows the phone.
2. **One unified Languages tab/menu** — a globe and/or the word "Languages" — offers selection of any language, for the user who wants to switch from the auto-detected one. Each language is named in its own language. Manual choice is remembered; an explicit language URL always wins; there is no auto-redirect trap in any language (staging trapped visitors on blank Arabic; that must never recur).
3. **English fallback, per line.** Any line whose translation is missing or fails checks shows in English. A broken or missing language degrades to English lines, never a blank page.

**How it works underneath — the same model as the app (0.11.0):**

Sphere's app team solved this globally rather than per-language. One English wording list is the master (325 lines in the app). Sphere Cloud translates it **once per language**, shared by all users, and stores it; each phone/browser keeps its copy and works immediately. Before a translated line is shown it is checked: placeholders for numbers and names intact, line not empty or still English, right script for the language, sensible length; a failed line is retried once, then left in English. About 22 common languages are pre-translated by CI so most users never see an English first launch; other languages translate on first request (about a minute in English the first time, then stored for everyone). It is Sphere's own English wording being translated, not user content, so no user data leaves the phone for UI translation. The app offers follow-the-phone (default), English, or any of 72 languages in Settings → Languages → Sphere's language. We do not headline the number in the UI — just "Languages" or a globe.

**What this means for website build:**

- One template, one English wording list — every visible string, including controls, placeholders, aria labels, captions and card artwork words. No text baked into video or images.
- Register the website wording list with the same Sphere Cloud translation backend, the way an app build registers its list, and confirm the preload language set with app/backend dev before launch traffic arrives. Coordinate the endpoint, language list and preload set with them first; do not invent a parallel translation pipeline.
- **Brief, simple wording is the safety net.** Short, plain lines, one idea per sentence, no idioms or nested clauses, few numbers-and-words constructions. This is not a style preference: simple wording is what makes machine translation into every language accurate, and what makes the English fallback readable. Copy that is clever in English and broken in forty languages is a defect. Site wording comes from the agreed English master; do not invent app wording for the site — the app is the source of truth for any app wording shown.
- Right-to-left follows the chosen language, not the device: Arabic, Hebrew, Persian and Urdu mirror from the same layout via logical CSS properties and `dir=rtl`. Codes, links and code fields always stay left-to-right. Test at phone and desktop width in at least one long-word LTR language and one RTL language.
- Privacy, deletion and store text go through the same route, with a clear "English version prevails" note. Nobody hand-writes each language.
- Launch gate: a language appears in the Languages menu only when its stored translation passes the line checks and the page paints correctly, RTL included.
- Framing language (the language of the drafted message) is a separate app choice. Do not confuse it with UI/site language anywhere in copy or build.

In the prototype you will see English/French/Arabic demo switching inside the Languages menu. That is a demo of the mechanism with the translations we have to hand, not the offer. The offer is: detected automatically, switchable to any language, English filling any gap.

## 7. Copy and consistency rules

- Keep the voice: short, plain, concrete. "Capture here. Drop it there." "Whole threads, read at scroll speed." "You see that it was given. Not who."
- Tell both halves of the privacy story: on-phone by default; optional, consented Sphere Cloud clearly described and reversible. "No ads, no analytics, no tracking" may stay. Do not repeat the old "One purchase. No subscriptions, no ads" line. Do not publish any price until Yacine confirms it.
- State honestly that an account is required to capture; the privacy page already does, the home page must too.
- No empty cards, no internal notes, no untranslated controls ship. If a card has nothing to say yet, cut the card.
- Plus is currently mentioned without a price; either Yacine confirms a price or the mention goes. That is his call (§10), not a copywriter's.

## 8. Wallet: the new feature page and the friend's page

Added 15 Dec, designed by the design team, built in the app as 0.11.1. Two pages:

**`/wallet`** — linked from main navigation. Hero with the Wallet itself: tap the case to fan the five cards (Emerald, Brass, Dawn, Lagoon, Dusk), tap again to close (closed cards peek 42dp), tap a card to see it full size as "the image your friend receives". Then the five-card set, Give a card in three steps (Settings → Gifts → Wallet, pick a card, share), What your friend does in four steps, a GIVEN card with date and struck-through code, six rules, a short privacy box, and a "Have a code?" field that accepts any case, spaces or dashes — including no dashes at all (`SPHR7K2Q9M` reads as `SPHR-7K2-Q9M`) — checks the format, and opens the friend's page.

**`/g/<code>`** — the link printed on every shared card. Brass gift panel, "A friend sent you 30 days of Plus", the code with a Copy button, Get Sphere on Google Play (code rides along as install referrer), "I already have Sphere", separate states for not-Android, Play listing not public yet, and broken/incomplete link. The page never checks whether a code is valid or used; the app does that and explains refusals in one line.

**Rules, as confirmed 15 Dec (defaults are no longer open questions):** five `SPHR-XXX-XXX` codes per account on first Wallet open, no refill; a card never given is quietly replaced in the same slot after 12 months (not a refill; a given card is never replaced); any account without paid Plus that has not had a gift can redeem, one gift per account; a refused card stays unused and can be passed on; the giver sees only "given" and the date, nothing about the friend. "Add my name" is drawn into the shared image only, never saved or sent; sharing carries the link alone, no caption. Deleting an account deletes all its Wallet codes; a friend's running Plus is unaffected.

**Status, honestly:** the backend fixes (one-gift race, no-dash codes, quiet re-mint) are committed and tested, but **not deployed** — the push that deploys Sphere Cloud was denied and is still the step that makes gifting live. Until it lands, app cards show "Not ready yet" and the website must not promise live gifting. Keep the Play-not-live state (`playLive = false`) as the default until Yacine says the listing is public.

**`/g/*` must-haves for dev:** `noindex,nofollow` and `no-referrer` on every gift page; never log the code in analytics, error reports or server logs — treat it like a password; generic Open Graph tags for every code, code never in og tags or page title; `/.well-known/assetlinks.json` so gift links open Sphere directly when installed (needs the Play app-signing fingerprint from Play Console → App integrity); any `/g/<anything>` returns the page with its broken-link state, never a 404. Until assetlinks is in place, gift links open the web page and typing the code under "Have a code?" works — that path must always work.

## 9. Trajectory: where this is going

1. **Now:** build the production site from the prototype foundation — five home sections, Wallet, friend's page, privacy/deletion — on the one-template Languages model. Staging should become recognisably this build; the gap note already prepared lists exactly where current staging differs.
2. **Next:** register the website wording list with the translation backend, confirm preload languages, wire Join submissions to wherever Yacine decides, assetlinks with the signing fingerprint, QA gate (§11) green on staging.
3. **Then:** fresh recordings and screenshots once the final UI is coherent with the app, dropped into the fixed slots; launch timing is Yacine's call — it was "a couple of days" on 13 Dec, scope has moved since (Wallet, additional changes), so do not treat that as a dated schedule.
4. **After launch:** pricing if/when confirmed, Play badge when the listing is public, tightening of Wallet abuse rules if the data says so (rules live in one place, so tightening is small), framing-language changes the app team has queued after Wallet.

Throughout: one foundation, one wording list, one Languages model, actual UI. New features fold into this structure the way Wallet did — a nav page, real artwork, strings in the master list — rather than spawning parallel versions.

## 10. Open decisions — Yacine's, with recommended defaults

Work should not block on these; build to the default and flag where you did.

- **Exact launch day/time** — or "ship when the QA gate passes".
- **Translation endpoint** — confirm with app dev that it is live and agree the preload set; default: build the one-template English site with fallback and wire translation when it lands.
- **Plus price** — default: publish no price, keep "All features open while plans are being set up", add pricing when confirmed.
- **Join destination and Play badge** — default: Join form only, no badge until the public listing is live; Yacine to say where submissions go.
- **Wallet** — Play listing public at Wallet launch? Play package name and signing fingerprint. Privacy-page gift-code lines.
- **Wallet abuse choice before production** — Wallet only after an account is 7 days old, redeem only by accounts under 30 days, or accept the risk for now (fine for internal testing; decide before production).

## 11. QA gate — definition of done

- Home, Wallet, friend's page, privacy and deletion paint in English, one preloaded LTR language and one RTL language, mobile and desktop.
- Auto-detection lands in the browser's language; Languages menu switches to any offered language and back to English; manual choice remembered; explicit language URL respected; no redirect trap.
- A deliberately missing/broken translated line falls back to English, never blank.
- Wording list registered with backend; preload languages confirmed ready.
- 4 minis, drop-down menu, framing card, Settings home, capture bar and Wallet cards match latest-build sources side by side; no framing sheet anywhere; ladder ends disable correctly.
- Wallet: fan open/close, card dialog, code field accepts no-dash/lowercase/spaced forms and rejects look-alike characters, friend-page states (Android / not Android / Play not live / broken link) all render, code stays LTR in RTL.
- Join form validation and success state; keyboard focus visible; reduced motion respected.
- No empty cards, internal notes, untranslated controls, prices or private values.
- Staging `noindex` vs production meta verified; `sphere.kubeai.info` untouched until this gate passes, with the previous build kept as rollback.

## 12. What I need from each team

**Design team:** design within this foundation — five sections, Wallet, one identity, actual UI surfaces. Flag any surface where you have no current source rather than redrawing from memory. Keep wording brief and simple enough to translate; if a line needs an idiom to work, rewrite the line. Note the Languages correction in §6: please retire French/Arabic framing in boards and briefs so it stops re-entering the build.

**Dev team:** build one template with one English wording list; coordinate the translation endpoint, preload set, Join destination and assetlinks fingerprint early, because those are the long poles. Treat `/g/*` codes like passwords. Keep staging honest — if it is not yet this build, say what is missing rather than letting it look finished.

**Both:** if this brief and an older document disagree, this brief wins; if this brief and Yacine disagree, Yacine wins — ask him, and tell me so the brief and handoff get updated together. A correction that lands in only one document will reach a team in its superseded form.

Thank you for the work that got Sphere here — the copy voice, the privacy pages, the Wallet design and boards are all foundations this build stands on. The aim now is one site, in every visitor's language, showing the real product simply.

— Muse, for Yacine

---

## Addendum — 17 Dec 2026: UI finalised, app 0.11.5 live through Play

Yacine, 17 Dec: additional UI updates are now finalised; the new build **0.11.5 updated through Play successfully, all fixes and adjustments tested and running smoothly**. Source: Drive folder "Sphere UI final" (`1Z83VKGJ2weXsv8e1yjB8DSOZcbqV9t3n`) and "Sphere website brief: updates through 0.11.5" (16 Dec). Where this addendum and the brief above disagree, this addendum wins.

### What changed

- **Fresh assets unblocked.** Recordings/screenshots were waiting for the final UI to be coherent with the app; the UI is now finalised. Use real S24 screenshots of 0.11.5 for the live page and Play listing. The 12 app renders in Drive are design boards, fine for layout, not device screenshots — do not ship boards as product shots.
- **Gift page spec updated (renders G1–G6 + HTML reference in Drive).** Heading "You have 30 days of Plus.", line "A gift from a Sphere user. Sphere moves what you read in one app into another, from a floating sphere.", Emerald card picture slightly tilted (no sender name, no "1 of 5" — page cannot know either), code large monospace with outline Copy button ("✓ Copied" 2s), brass Play button `https://play.google.com/store/apps/details?id=app.scrollrsi.sphere&referrer=code%3D<code>`, three steps (install, sign in with Google, redeem — code filled in, else "Have a code?"), small print "30 days of Plus. Nothing to pay, no card, no renewal. Sphere checks the code when you redeem it.", footer Privacy + "Already have Sphere? Open this link on your phone." Desktop two columns, card right, plus real per-page QR ("On a computer? Scan with your Android phone"). Missing code: "This link is missing its code." + Play button. Page never asks for anything, never checks code against Sphere Cloud; uppercase display, accept with/without dashes; noindex, no analytics recording code; dark default following system, light variant, mobile first.
- **Package name known:** `app.scrollrsi.sphere`. Still owner-only: Play app-signing SHA-256 for `assetlinks.json` (Play Console › App integrity; exact JSON in app repo `docs/wallet-website.md`, side-loaded entry already filled). Serve as application/json, no redirect.
- **Framing in any language shipped (0.11.5).** Framing language picker: capture's language (default), Sphere's language, phone's languages, then all 72 by own names with search. Website copy may now say capture in one language, message in another, any of 72. This closes the "framing-language pending" item.
- **Wallet compact holder.** Stitched leather holder, 244dp wide, each card in its own pocket (40dp top + lip, 48dp strips, last card ~54% visible), pressed-in initial stamp (in-app only, never on cards/share image). Cards, five designs, share image and flow unchanged. Website Wallet case should match the compact holder boards (W1–W6), superseding the earlier fan/42dp peek description where they differ.
- **Plans copy:** Free 30 framings/month; Plus 300 plus sorting and project briefs. **No prices on site until set in Play** (€3.99/€29.99 proposed, owner item); then "from €3.99 a month", Play shows local price. Earlier screenshot prices are superseded — do not publish them.
- **Privacy additions:** match in-app line "Captures stay on your phone. Framing and sorting send a capture's text to Sphere Cloud. Cloud reading sends its image." Sphere Cloud on Google Cloud, Gemini via Vertex AI **in the EU**; sign-in with Google; Plus via Play billing, Sphere never sees card details; gifts section as §8; account deletion in app and from site, captures stay on phone in Download/Sphere. Two backup AI providers installed but switched off — **do not name them** on the site until owner switches one on (SandBase processing location still to confirm). Avoid absolute promises ("never stored") unless confirmed.
- **Look tokens:** ground #101013 dark / #F9F6F0 light, cream ink #F3E7CB, day ink #191919, brass #C9A45C (gradient #F2D28A→#D4A955→#B88A3C), gold text #E0B865, sage #9BD6A7, plan green #0E3A2B. Type Sora headings, Inter text, JetBrains Mono codes. Sphere is the only saturated thing on a page.
- **Product-page "what's new" (0.11.0–0.11.5):** Sphere in your language (72, RTL, picks up phone language), framing in any language, Wallet, plans, recording that waits for you (set scroll speed/position, press play when ready), drag to capture (drop sphere on bar), Day/Night desk (sphere takes a new colour each day).
- **Launch checklist additions:** gift page on phone without Sphere, Copy, Play button carries code, install+sign-in shows code filled on Redeem, installed+assetlinks opens Redeem directly (Play deep-link tool), /g/hello missing-code page, noindex/no code in analytics, privacy gifts+Cloud sections, deletion reachable, dark/light 4.5:1, buttons ≥44px.

### Flagged discrepancy — Yacine to confirm

The 0.11.5 website brief's product table says "Five gift cards **a month**". Earlier confirmed Wallet rules (15 Dec) were five codes on first Wallet open, **no refill** (only quiet re-mint of a never-given expired card). Do not publish "a month" until Yacine confirms which is right; build copy to the no-refill rule meanwhile.

### Still open (owner)

Play signing SHA-256; Plus prices in Play; SandBase processing location before naming; self-gifting/abuse decision; Join destination; exact launch timing. Gifting live status: 0.11.5 is live through Play per Yacine — website team to confirm with app dev whether Wallet backend deploy (sphere-v2-ladder) has landed before promising live gifting in copy.
