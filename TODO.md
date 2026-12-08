# Smart Pantry — Build Tracker

Living backlog for the app. Keep this updated as items are added, started, or finished — this is the durable source of truth across sessions (don't rely on chat memory alone).

## Done so far

- Dashboard/Home screen with alert banner + Overview KPI tiles (Expired / Expiring Soon / Running Low, each counted independently; banner = exact sum of the three)
- Dashboard screen order finalized: Home → Pantry → Add → Shopping List → Insights → **Recipes last**
- Header simplified: app name, family badge, date, moon icon, "AG" avatar (greeting text and item-count text removed)
- Pantry screen: search, location/status filters (scrollable chip row, touch + mouse-wheel), sort modes, bare food-emoji icons, status pills, low/out/new mini-tags
- Add Items screen (4 input methods)
- Shopping List screen
- Visual overhaul to match user-supplied prototype: mint page background, pastel status-tint pills, flat bordered cards, single top-rounded device frame only (header/banner square, no double-rounding)
- Scrollbar/overscroll-bounce fix (scrollbar no longer bleeds above header)
- GitHub backup wired up and confirmed working (branch `claude/smart-pantry-dashboard-oc467f`)
- Overview KPI tiles condensed to a single line each (icon + label + number), shrinking the Home dashboard's vertical footprint
- "By Store" usuals view added to the Shop screen: filter saved usuals per grocery store (Kroger/Sprouts/Whole Foods/Costco/etc.), each showing live pantry status (fresh/expiring/low/not in pantry), with one-tap add to the shopping list — built to answer "what do I usually get at this store, and what do I actually need right now"

## Paused / deferred on purpose (explicitly set aside to revisit later)

- [ ] **"AG" avatar → real Settings/account screen.** Currently a static icon; user wants it eventually wired to an actual account/settings page.
- [ ] **Insights screen** — currently a placeholder. Planned scope: consumption trends + family favorite items/recipes. User said "we can discuss more" before building this out.
- [ ] **Recipes screen** — currently a placeholder. Full build explicitly deprioritized in favor of fixing dashboard order first; now unblocked, not yet started.
- [ ] **Full data-persistence rebuild** — move Pantry, Shopping List, Usuals, and Stores from in-page JS arrays to the Artifact's shared `db` capability, so data is real, persistent, and shared live between Ayana and her husband (not per-browser-tab). Explicitly agreed to tackle this *after* the Usuals/By-Store work below. Needs: declare `db` + `user` capabilities, write rules allowing both of them to read/write shared docs, migrate every render/mutation function from array access to `db` get/set/query, and a one-time decision on whether write access requires being signed in + granted Contributor access on the artifact, or is opened up to anyone with the link.
- [ ] **Dedicated Usuals *management* screen** — today items only become a "usual" by starring them from an existing Pantry item's detail view; there's no way to add a usual directly (e.g., a product you don't currently have in stock at all). Worth deciding if this is still wanted now that "By Store" (below) makes usuals much more visible/useful.

## New tweaks to triage

- [ ] *(none outstanding — last batch addressed: KPI tile layout, By Store usuals view)*

## Notes

- Live app: https://claude.ai/artifact/V9zmtfQcZW1fLbQEhpaNGo (always re-publish to this same URL, never create a new one)
- This file should be updated in the same commit as any feature work it tracks, so it never drifts out of sync.
