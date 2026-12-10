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
- Shop > By Store now has its own "+ Add an item" entry (prefilled with the selected store chip) — no need to switch back to "My list" to add something new while browsing by store
- "Preferred store" (optional) and "Save as a usual" (optional) are now available on every add path: the manual add form, and as a batch-level choice on the receipt/barcode/bluetooth scan-confirmation screen — previously "usual" could only be set after the fact from a pantry item's detail view
- Preferred store dropdowns (every form that has one) now include "+ Add a new store..." to create a store inline, no detour through Manage Stores
- My List rows: checkbox now only toggles "bought" when you tap the checkbox itself; tapping the item's name/qty opens a new per-item detail sheet (edit name/qty/price/aisle/store, toggle Save as a usual, or remove it)
- Optional Price field added anywhere an item can be typed in by hand (manual pantry add, shop add-item, shop item detail) — previously only demo/seeded items had a real price
- "Other" category (pantry) / aisle (shopping list) now prompts an optional free-text follow-up ("What kind of item?"), surfaced in the pantry item detail view — meant to be reviewed later as a signal for whether a new first-class category is needed
- Fixed: "+ Add a new store" silently failed to accept typed input — native `window.prompt()` is blocked inside the sandboxed artifact frame. Replaced with a proper in-page input modal, also reused for "+ Add a family member"
- Pantry item detail now has a real Edit mode (pencil icon): name, category (+ "Other" follow-up), storage location, expiration date, brand, size, price are all editable
- Fixed: Home dashboard's "Needs attention" list was static demo markup not wired to real pantry data or clickable to any detail — now rendered live from PANTRY, sorted by urgency, and each row opens that item's real detail sheet
- Family members (FAMILY) can be added inline from any "Who is this for?" picker (Pantry item detail, Shop item detail); header's "N members" count is now computed live instead of hardcoded
- Shop item detail: quantity is now a +/- stepper with a separate unit field (instead of one free-text string); added a "For" (family) row, matching pantry; "For" also added to the Shop "Add an item" form
- Fixed: opening the store/family picker from inside the Shop item detail form was silently discarding other unsaved edits in that same form (e.g. a quantity bump) — in-progress edits are now committed before the sub-picker opens
- **Profile screen built** (tap the "AG" avatar): family name is now editable and synced live into the header; family members managed as a proper add/remove list, not just inline from a picker
- Usuals are now editable everywhere they're listed (Add screen's "My usuals" strip, Shop → By Store) via a shared edit sheet (name/brand/size/category/price/store/family tag/remove) — confirmed: star-for-usual and edit-anywhere consistency was an explicit, confirmed ask, not a guess
- Add screen's "My usuals" caps at 4 with a "See all (N) in Shop ›" link into Shop → By Store
- Shop → By Store gained a Store/Person dimension toggle (chip row switches between store names and family member names), a running total ($ projected for everything currently shown), and direct "+ Add a store" / "Manage stores…" buttons (previously only reachable via a dropdown's inline option)
- An already-on-the-shopping-list usual now shows a persistent "✓ On list" state instead of only a toast that disappears; the add toast also says explicitly where it went ("Shop → My list") — answers "where does clicking +Add for water go?"
- Manual pantry-add form gained Size and For (family) fields it was missing, to match what item editing already offered
- Usual-star indicator now also shows on Shop "My List" rows, not just Pantry
- Fixed a serious bug caught before shipping: a `SHOP.some(...)` check added inside `renderByStore()` ran before `SHOP` itself was assigned later in the script, throwing on every call — as an uncaught top-level exception this would have silently blocked every `submit`/`change` handler registered after it from ever working. Guarded the same way other early-render code in the file already does.
- Confirmed via reproduction, not a code bug: the "cheese not under Kroger" and "cereal/Twin 2 not in By Store" reports — both scenarios worked correctly when rebuilt step by step; most likely cause was viewing a stale/pinned artifact link
- Shop screen's two-level toggle (My List/By Store, then a nested Store/Person sub-toggle) collapsed into one row: **List | Store | Person | Aisle** — Aisle is new, browsing usuals by category
- Stores and categories/aisles default to **alphabetical order** everywhere listed (dropdowns, chips, Group-by headers), with "Other" always pinned last
- Newly added pantry items now surface immediately — adding switches Pantry's sort to "Last added" so it's visible at the top instead of possibly many screens down an expiry-sorted list (root cause of "I don't see water on the list")
- Profile: each family member shows their usual count; clicking a name (not the X) opens a detail sheet — editable name (rename cascades everywhere that name was tagged) plus the list of usuals tagged to them
- Confirmed via reproduction, not a code bug: a usual tagged to Twin 2 does appear correctly under Shop → Person → Twin 2 — the real gap was that Profile had no per-person view at all until now
- **Real data-loss bug fixed:** new stores, family members, and edits were disappearing on reload/republish (Walmart, Amazon, Nana all reported lost) because nothing persisted anywhere — added a localStorage-based stopgap (same-browser only; see note below) with a reload-tested fix for an ordering bug that would have silently undone it
- Shop → Person → pick someone → "+ Add an item" now prefills the "For" field with that person instead of requiring it again
- Profile: family members can be drag-reordered (grip handle, works with mouse and touch); "Shared" stays pinned last
- Manage Stores: stores list alphabetically by default, with the same grip-handle drag-reorder as family members; a custom order (once set) applies everywhere stores are listed (chips, dropdowns, Group-by headers), with a "Reset to alphabetical order" action to undo it — persists via the localStorage stopgap like everything else
- Shop "Add an item" form's Quantity field now matches the item detail/edit form exactly (stepper + unit, instead of a single free-text field), and both gained an optional Size field (parity with Pantry); shopping list rows show Size when set
- Renamed the Pantry manual-add submit button from "Add to pantry" to "Add item" — "Pantry" was also one of the four storage-location choices in that same form, so the button text overloaded the word confusingly
- **Unified Pantry/Shop/Usual item screens into one view+edit pattern**, per explicit direction after a compare/contrast request: Shop items and Usuals previously had a single "everything editable in one form" sheet, structurally unlike Pantry's richer "view (hero, status badges, live stepper) + separate pencil-edit sub-form." Both now match Pantry's pattern exactly — same hero/badge/info-card structure, tappable Store/For picker rows, live controls (quantity stepper + Bought switch for Shop; live pantry-status badge for Usuals), Save-as-usual star on Shop items, and Add-to-list/Add-to-pantry actions on Usuals.
- Reordered Pantry's own edit sheet to match the newer, cleaner field-grouping convention (Brand+Size together, Price on its own line, Expiration on its own line — previously Expiration and Price were paired together, which read as an odd, unrelated pairing)
- **Add forms now autofill from a known match.** Typing an item name on the manual Pantry add form or the Shop "Add an item" form checks it against existing usuals/pantry items by exact name; on a match, autofills category/aisle, size, price, preferred store, and "For" instead of asking to retype what's already known.

## Paused / deferred on purpose (explicitly set aside to revisit later)

- [ ] **Insights screen** — currently a placeholder, but priority is rising (explicitly flagged by user more than once). Planned scope so far: consumption trends + family favorite items/recipes, **plus** a per-family-member view — "all items tagged to me or Husband" — surfaced as its own screen/filter, proposed home: Insights. (Note: Shop → By Store → "By Person" now covers *usuals* filtered by person; the Insights ask is broader — all activity/items tied to a person, not just their usuals.)
- [ ] **Recipes screen** — currently a placeholder. Full build explicitly deprioritized in favor of fixing dashboard order first; now unblocked, not yet started.
- [ ] **Full data-persistence rebuild** — move Pantry, Shopping List, Usuals, Stores, and Family from in-page JS arrays to the Artifact's shared `db` capability, so data is real, persistent, and shared live between Ayana and her husband (not per-browser-tab). Needs: declare `db` + `user` capabilities, write rules allowing both of them to read/write shared docs, migrate every render/mutation function from array access to `db` get/set/query, and a one-time decision on whether write access requires being signed in + granted Contributor access on the artifact, or is opened up to anyone with the link.
- [ ] **Real account behind "AG"** — Profile screen exists now, but it's explicitly a placeholder (no sign-in, no email, nothing backing it beyond this app's own data). Revisit once/if that's wanted.
- [ ] **Shop "My List" filtered/grouped by person** — the Store/Person/Aisle dimensions currently only apply to the *usuals* browser (Shop → Store/Person/Aisle tabs); the actual shopping list (My List, with its existing Group by Aisle/Store) doesn't yet have a Group by Person option.
- [ ] **Drag-and-drop custom ordering for Aisles** — Family members (Profile) and Stores (Manage Stores) now have it; Aisles still only have the alphabetical default, no custom override yet. Same underlying mechanism (pointer-events based reorder) should extend cleanly.
- [ ] **Full data-persistence rebuild (shared `db` capability) — priority raised.** The localStorage stopgap (above) fixes same-browser data loss, but does **not** sync between Ayana's and her husband's devices/browsers — each still only sees their own local copy. Given how much real usage (stores, family members, usuals) is accumulating now, this should move up the queue rather than continue being deferred indefinitely.

## New tweaks to triage

- [ ] *(none outstanding)*

## Review periodically

- [ ] **"Other" category entries** — once there's real usage, check which pantry items/shopping items have a "Category details" / otherNote filled in. Repeated patterns are a signal to promote "Other: X" into its own first-class category.

## Answered, no build needed

- **"Is there a way to see all my usuals on a screen?"** — yes: Shop → By Store → "All" chip (the default selected filter).
- **"Total projected grocery bill of items that need to be purchased"** — already shown: the "$X to go" figure in Shop → My List's summary sums the price of every unchecked (not-yet-bought) item live as prices are added.

## Notes

- Live app: https://claude.ai/artifact/V9zmtfQcZW1fLbQEhpaNGo (always re-publish to this same URL, never create a new one)
- This file should be updated in the same commit as any feature work it tracks, so it never drifts out of sync.
