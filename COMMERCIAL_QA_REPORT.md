# Kids World v1.0.39 – Commercial Edition | QA report

Base: complete v1.0.38 GitHub Pages ZIP recovered from the previous conversation. This release adds an internal commercial UX foundation, not a licensed or store-ready paid application. No deployment, real billing or native build was performed.

## What changed
- Free preview: 12 playable titles, 36 locked titles; three Free games per category. Separate full internal QA build exposes all 48 for testing. All 48 game engines are retained; QA access is a build flag, never proof of payment.
- Availability badges, search/filter, edition overview and neutral lock dialog. Setup, actual start, Smart Learning, expedition and resume entry points check the central edition policy; saved plans and historic achievements are retained. The parent edition panel uses an arithmetic prototype gate; planned prices and disabled purchase/restore controls are visible only after that gate. No real payment/restore, no new SDK, advertising, tracking, server dependency or account requirement added.
- Croatian and English UI strings for new components. Versioned resource paths and SHA-256 offline manifest updated. Backup storage key and format preserved. Standalone public presentation draft contains only cover art, static HTML/CSS and language selector; no playable games or game engine.
- Bilingual privacy notice draft with placeholders; final operator details, hosting logs, real store data flow, content rights and compliance remain to be verified.

## Executed programmatic tests
Node 22 VM loaded the actual HTML script order and all JavaScript files against a minimal simulated DOM/storage (not a browser UI). The test seed included v1.0.38-style data, 27 stars, 45 XP and progress in the locked Rocket Dash game, plus bogus premium flags in backup/local storage and URL. The profile and recorded stats were retained, and fake premium flags did not unlock the free build.

| Test | Free preview | QA Full |
|---|---:|---:|
| Registered catalog entries | 48 | 48 |
| Registered game engines | 48 | 48 |
| Allowed by edition policy | 12 | 48 |
| Locked by edition policy | 36 | 0 |
| Free games per category | 3 each | 3 each |
| Generated catalogue HTML card count | 48 | 48 |
| Direct lock checks (36 unique IDs) | 36 pass | not applicable |
| Entry point lock checks (setup/start/resume/smart + one expedition) | 145 pass | not applicable |
| Historical profile/stats preserved on load | pass | pass |
| Parent challenge wrong/right input, price visibility, disabled billing | pass (simulated) | pass (simulated) |
| New HR/EN translation lookup samples | pass | pass |
| Service-worker asset list vs manifest | 297 entries incl. manifest | 297 entries incl. manifest |
| Exact byte lengths + SHA-256 file verification | 296/296 | 296/296 |

## Validation limitations and next steps
A real Chromium session could not open the local HTTP server: the environment's managed browser policy returned `ERR_BLOCKED_BY_ADMINISTRATOR`. No browser policy was changed. Thus there is no verified pixel screenshot, responsive layout/interaction test, actual service-worker installation/offline reload test or end-to-end gameplay regression result for this release. These remain mandatory on Windows/Android/iOS before release. Earlier v1.0.38 QA results are not counted as v1.0.39 gameplay tests. No real receipt, restore, pending transaction, refund or store sandbox test was possible because no payment integration exists. The browser-side lock is not DRM; both PRIVATE bundles contain all source code. Never publish them to the current public GitHub Pages repository. The public presentation is separate and non-playable; copyright/asset rights have not been independently cleared. Existing older public source, if any, may already have been copied and cannot be recalled by these files. No legal or platform compliance is certified.

## Local verification instructions
1. Extract Free and QA Full into separate folders. Run Python HTTP servers on ports 8039 and 8040 separately (see COMMERCIAL_README.md). Use a new local browser profile or back up current data first.
2. Test Free catalog: 48 covers, 12 selectable games, 36 neutral lock dialogs, Free/Premium filter + search, smart plan and map locks. Test several levels in each free game; then test all 48 in QA Full. Check HR/EN and mobile/tablet desktop layouts.
3. Test parental gate, wrong/correct answers, disabled billing. Export/import a copy from the prior version; locked game progress should remain and become visible in QA Full. Verify the offline package in Settings; go offline and reload once the service worker is active.
4. Review the separate public presentation locally. Do not deploy full-source packages or claim purchases are available. Proceed with native Android and verified store billing only after these checks.
