---
name: aso-google-checks
description: Check Google Play listing fields, graphics, localization and testing constraints.
---

# Google Play checks

Sources reviewed 2026-11-09. Apply these checks alongside the shared ASO workflow. Recheck relevant live Google documentation and the actual Play Console surface before submission; platform fields and experiment definitions change. External links provide authority and optional verification, not missing procedural steps.

## Listing and discovery

- [Listing setup](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en): draft an app name within 30 characters, a short description within 80, and a full description within 4,000. Use the Android package ID as identity. Google Play has no Apple-style subtitle or private keyword field. Keep a separate draft per language and verify literal final strings in the submission surface.
- [Listing best practices](https://support.google.com/googleplay/android-developer/answer/13393723?hl=en) and [metadata policy](https://support.google.com/googleplay/android-developer/answer/9898842?hl=en): explain the actual functionality and strongest benefits in readable copy. Make the short description a distinct pitch, then expand supported workflows and purchase expectations in the full description. Avoid irrelevant repetition, deceptive endorsements, ranking/promotional claims or a block of keywords. There is no supported universal keyword-density target or published deterministic ranking formula.
- [Categories and tags](https://support.google.com/googleplay/android-developer/answer/9859673?hl=en): choose the category and up to five tags that clearly match the listing and app experience. Reassess them when functionality changes. Track Search and Explore separately after a change; choosing an adjacent popular category is not evidence of relevant demand.
- [Preview assets](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en), rechecked 2026-11-19: brief the icon, feature graphic, Android screenshots and optional preview video for their actual placements. Show the shipping Android experience; do not reuse iPhone captures or unshipped features. Prioritize UI in the first three screenshots; Google recommends taglines only when needed, within 20% of the image. Its recommendation formats and supported devices can require more assets than a simple phone listing. Check dimensions, crops, content rules and device counts before final files; one or two product moments do not waive those requirements. Keep messages legible, localize overlays and remove stale holiday art promptly. Do not apply Apple's majority rule as Play policy or assume an Apple marketing-only card is suitable for Play.

## Targeting and experiments

- [Custom store listings](https://support.google.com/googleplay/android-developer/answer/9867158?hl=en): choose a supported country, search-keyword, campaign or user-segment audience when it has a specific purpose. Align its name, descriptions and assets with that intent. Set the listing's default language and add translations explicitly; custom listings are not automatically translated. Check actual eligibility and the page shown to the intended user. Comparing different audiences does not isolate the listing's effect.
- [Store listing experiments](https://support.google.com/googleplay/android-developer/answer/12053285?hl=en): default experiments cover graphics; localized experiments also cover descriptions. Inspect eligible assets and metric in the current UI. Use the traffic estimate, minimum detectable effect and confidence interval. Current guidance permits up to two test variants and stops experiments after six months. Target metrics include unique user install, open or pre-registration clicks; preserve their definitions. Do not transfer Apple's 90-day limit, assume a fixed seven-day result, or call this a randomized title/category/tag test. More-data-needed and draw outcomes need explicit next actions.

## Quality and measurement

- [Android vitals](https://developer.android.com/google/play/vitals): inspect available crash/ANR and other core-quality evidence because quality can affect Play visibility. Thresholds and rollout dates vary by metric; verify the current ones when making a specific claim. Public reviews and modeled estimates cannot establish a console threshold breach. Treat a demonstrated reliability defect as product work, with its own acceptance check.
- [Native review requests](https://developer.android.com/guide/playcore/in-app-review): choose an appropriate point after experienced value and follow the native flow. Do not screen users with a sentiment question, incentivize ratings or assume every request displays a prompt. Prompt implementation and live review replies require the user's action authorization.

Keep Play Console measurements separate from App Store Connect: record listing/audience, locale, acquisition source, date range, users/devices and metric definitions. Public research tools cannot supply private console analytics or run a console experiment. When missing, finish the public audit and draft, identify the required export or access, and keep feasibility and outcomes unknown.
