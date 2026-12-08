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

## Paused / deferred on purpose (explicitly set aside to revisit later)

- [ ] **"AG" avatar → real Settings/account screen.** Currently a static icon; user wants it eventually wired to an actual account/settings page.
- [ ] **Insights screen** — currently a placeholder. Planned scope: consumption trends + family favorite items/recipes. User said "we can discuss more" before building this out.
- [ ] **Recipes screen** — currently a placeholder. Full build explicitly deprioritized in favor of fixing dashboard order first; now unblocked, not yet started.

## New tweaks to triage (from latest re-review)

- [ ] *(waiting on user to list what they noticed on re-opening the app)*

## Notes

- Live app: https://claude.ai/artifact/V9zmtfQcZW1fLbQEhpaNGo (always re-publish to this same URL, never create a new one)
- This file should be updated in the same commit as any feature work it tracks, so it never drifts out of sync.
