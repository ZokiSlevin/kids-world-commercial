# Kids World v1.0.39 – Commercial Edition (development preview)

**PRIVATE SOURCE — DO NOT UPLOAD TO A PUBLIC REPOSITORY OR PUBLISH ON GITHUB PAGES.**

Base: v1.0.38 Visual Final Polish. All 48 game engines, artwork, language catalogues, profile/progress schema and existing offline assets are retained. The Free preview locks 36 games via common application entry points; the separate QA Full build permits all 48 for internal tests. Browser-side access gates are UX, not DRM or verified purchase entitlement. No real payment, receipt, store SKU, restore, or native app is implemented. Both builds contain the complete source.

## Run (Windows PowerShell)
Extract into separate folders. In each folder, run `python -m http.server 8039 --bind 127.0.0.1` (Free) or `python -m http.server 8040 --bind 127.0.0.1` (QA Full), and open the corresponding localhost URL in a browser. Use separate ports so browser storage and service-worker caches are isolated. If testing an in-place update from v1.0.38 on the same origin, export your backup first and use the existing update workflow. New origins do not automatically share saves; use existing export/import. No changes were made to the original backup format or storage key. Do not deploy the QA Full package to customers.

## Free catalog proposal (3 per group)
- Learning: Baloni WOW, Memory World, English Quest.
- Fun/creativity: Magic Paint, Fruit Catch, Dino World.
- Logic: Čarobna crta, Sudoku World, Tangram World.
- Arcade: Brick Breaker World, Snake Adventure, Pong Arena.

The precise set is a proposal, easy to adjust in `commercial.js`. Existing historical progress for locked games is retained. The game browser has an availability filter and badges; direct setup, start, smart, expedition and resume entry points check the central edition policy before changing game state. Other world/plan/reward views retain their historical catalogue and may display tasks for locked titles; clicking them does not grant access. In-game linked launches to locked titles stay in the current game. No prices or purchase buttons in the child game dialog. Parent info is behind a simple arithmetic UX gate, not certified age verification or security; prices are explicitly planned (6.99 / 9.99 EUR), payment/restore are disabled. The QA mode is selected at build time, not by player profile, URL, backup or local storage.

## Native integration still required
Product ID proposal: `kids_world_full_unlock` (non-consumable one-time purchase). Create the actual product in Play Console / App Store Connect. Load localized store pricing, handle completed/pending/cancelled purchases, verify ownership, acknowledge delivery where required, restore on reinstall and store verified device-local entitlement for offline play. Purchase/restore must be online through the platform; gameplay remains offline. Do not use the QA flag as proof of purchase. A secure backend for verification/revocation is recommended by Google; design this without a Kids World account or online gameplay dependency. Native store account/payment infrastructure is separate from local player profiles. Add a native bridge and test with store sandbox/licence testers before release. Validate parental gate, privacy notices, data safety, target age, permissions and asset rights before submission. No platform approval is claimed.

## Official implementation references (review before submission)
- https://developer.android.com/google/play/billing/lifecycle/one-time
- https://developer.android.com/google/play/billing/integrate
- https://support.google.com/googleplay/android-developer/answer/9893335
- https://developer.apple.com/app-store/review/guidelines/

See the original README below for historical features and backup/offline instructions.
