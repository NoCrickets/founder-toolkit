---
name: aso-apple-checks
description: Check Apple App Store fields, screenshots, product pages, localization and testing constraints.
---

# Apple checks

Sources reviewed 2026-11-07. Recheck relevant live Apple documentation before preparing a submission: platform fields and product capabilities change.

Screenshot guidance rechecked 2026-11-19 against Apple's detailed 2.3.3 reference below.

- [Product page](https://developer.apple.com/app-store/product-page/): app name and subtitle allow 30 characters each; promotional text allows 170; description allows 4,000. Write accurate benefit-led copy and inspect its visible presentation. Promotional text can change independently of a new version. Check the current field's editing/submission constraints rather than assuming all metadata has the same lifecycle.
- [Platform version information](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information): use the current field reference for format and validation. Apple's overview describes the keyword limit as 100 characters while the reference has described 100 bytes. Report character and UTF-8 byte counts for localized keyword fields, validate against the actual submission surface, and flag a discrepancy rather than silently truncating or claiming a universal limit. Preserve the intended wording when revising.
- [App Store search](https://developer.apple.com/app-store/search/): Apple names title, subtitle, keywords and primary category among text-relevance factors, alongside behavioral signals. It does not publish deterministic ranking weights. Use relevant comma-separated keywords without spaces after separators; avoid duplicates, irrelevant terms and unauthorized competitor marks. Apple now documents assigning keywords to custom product pages; don't repeat old claims that these pages are exclusively reachable through paid links.
- [Product Page Optimization](https://developer.apple.com/app-store/product-page-optimization/): supported assets are icons, screenshots and previews, with up to three treatments. PPO does not test the app name, subtitle or keyword metadata. Tests can run up to 90 days and need approved assets. Alternate icons require binary inclusion. Use the built-in duration/traffic estimate and evidence of adequate confidence. Compare that estimate with the remaining seasonal window; a small app may lack the traffic to learn. Do not promise a conclusive test in an arbitrary week.
- [Show your app in use, guideline 2.3.3](https://developer.apple.com/help/app-review/guideline-reference/2-3-3-screenshots): more than half the screenshots for each supported device must show the app in use, and each localization is assessed separately. Two of three, or three of four, must qualify. The remaining cards may use accurate marketing material. Captions and promotional framing are allowed when the app's main functionality remains clear; small decorative UI, generic login or splash screens do not establish use. One or two distinct core product moments can suffice for a simple app. Count qualifying cards, not distinct screens; do not add Settings filler or obscure the interface to meet a quota. Check every locale/device set and treatment.
- [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/): review current accurate-metadata and ratings/reviews rules before implementation. Product claims, assets and age suitability must match the app. No fabricated reviews or paid/incentivized positive ratings. Use compliant system review prompting, not a sentiment-screening funnel that sends only happy users to the store.

## Validation checklist

Count final literal strings, including punctuation and spaces. For keywords also inspect UTF-8 bytes and separator whitespace; warn about duplicates across fields without claiming every locale's inflections are indexed identically. Verify each term against the actual product. Recheck screenshots against current device specifications, not a copied fixed pixel-size table. Label untranslated/unsupported functionality. Treat review prompts, paid tests and live metadata edits as separate implementation tasks.
