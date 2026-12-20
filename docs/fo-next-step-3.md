# Next step for Fo — milestone 3 translation endpoint

20 Dec 2026. PR #16 merged 44bd1b3. Milestone 2 complete (home, Wallet, privacy, deletion, gift).

Milestone 3: translation endpoint wiring.
- First confirm with app dev: endpoint live? URL/auth, language list (72), preload set, wording registration process. Report findings before building if endpoint not live — do not fake it with more hand files.
- Register one English master wording list (all pages incl. controls/aria/captions/legal). Translated once per language via Sphere Cloud, stored/cached, per-line checks (placeholders, script, length, not English), English fallback, retry once.
- Unified Languages tab lists all languages in own names; detection first, manual choice stored, ?lang= wins, RTL ar/he/fa/ur, codes/links LTR.
- Remove interim fr/ar hand files once endpoint serves them; keep English master only.
- QA: one long-word LTR + Arabic + one more RTL, fallback simulation, console clean (also close open home console glance).
Branch/PR, Muse review before merge. Synthetic clips milestone 4 when supplied.
