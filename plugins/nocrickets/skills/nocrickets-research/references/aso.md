---
name: aso-workflow
description: Plan an Apple App Store or Google Play audit, localized listing, screenshot brief and experiment.
---

# App Store optimization

Start with the decision. Does the app need more people to find it, more of those people to install it, or more customers to get value after installing? Choose the change that addresses that problem.

For each requested store, deliver an audit, a listing draft, a brief for the assets and one next test. Keep the app ID, storefront, shipping features, rankings and metrics separate. Cite the platform rule or the observation behind each recommendation.

## Establish the actual decision

Resolve app/store ID, developer, storefront, language, current live version, audience and release window. Use existing context first. Ask only for a missing input that blocks the requested outcome; otherwise record assumptions and deliver a bounded draft. Distinguish the payer from the user, particularly for family apps. Verify the shipping experience, supported languages, price and purchase model before writing claims.

| Decision | Apple App Store | Google Play |
| --- | --- | --- |
| Exact identity | Numeric-string Apple app ID | Android package ID from the Play listing URL |
| Listing copy | Name, subtitle, private keywords, description and promotional text | Name, short description and full description; no Apple-style private keyword field or subtitle |
| Creative brief | iOS/iPadOS captures, icon and app preview as applicable | Android captures, icon, feature graphic and preview video as applicable |
| Relevant experiment | Product Page Optimization for supported creative assets | Store listing experiments for default graphics or localized descriptions/graphics |
| Targeted page | Custom Product Page | Custom store listing |
| Platform checks | [Apple checks](aso-apple.md) | [Google Play checks](aso-google.md) |

Choose the bottleneck: discovery, search-result appeal, listing conversion, activation or purchase. More indexed terms or higher positions measure discovery; they do not establish query demand, installs or paying customers. Conversion measures response among reached users, not total market demand. A prelaunch app has no production baseline; do not invent one. Collect available first-party baseline with date range, geography, traffic source and metric definitions. If unavailable, continue public-listing research and label the measurement gap.

## Check the market and the storefront

Start with supplied current evidence. For an open-ended audit, use your own web search to check alternatives and find independent customer accounts in the target market. Use NoCrickets to inspect the exact storefront. For example, if buyers say they switched for shared schedules, check whether the closest rival has since added sharing. Compare current listings and recent reviews before leading with that claim. A discussion among developers may miss what shift workers need.

Read the [store research workflow](app-research.md), available through `get_research_guide` as `app-research`, for listing, review, ranking and market research examples. Select the checks that could change the proposed metadata, audience or creative.

1. Discover with `search_capabilities` for the needed evidence (app listings, app reviews, store search results, keyword metrics, community discussions). Inspect each returned schema with `get_capability`; capability IDs and arguments must come from current discovery.
2. Execute only bounded, relevant queries within the approved shared research budget. Store a unique `request_id` before `execute_capability`. After uncertainty, use `get_capability_operation` rather than creating a duplicate paid request. Follow pagination and report incomplete coverage.
3. Retain exact app identity, requested/effective locale, retrieval/cache date, source URLs and metric definitions. No caller cache bypass or force-refresh is assumed.

If a source fails or misses the target locale, continue with other authorized sources or supplied exports. Identify what remains unverified. Do not claim NoCrickets has App Store Connect or Play Console analytics, listing-write access, advertising-account access, or a general web-search tool. Use caller-native browsing for current platform documentation. Never send private analytics or unreleased product details to a provider merely to search public listings.

Use `store: "apple"` or `store: "google"` with the normalized listing/search/review capabilities, and keep the country and language explicit. Use `platform` for ranking queries and inspect the location and language fields in each schema. `get_keyword_metrics` measures web search and advertising. It cannot establish demand in either store. Use store-specific evidence from the bundled tool map; do not substitute generic web volume, the other store's data or US-only keyword profiles for missing local demand.

A small comparison set should cover close substitutes and a relevant successful listing, not only category giants. Inspect real assets and pricing. Competitor keyword fields are not public: distinguish visible text from an inferred target. Reviews reveal vocabulary and unmet expectations, not a representative survey. Record sample size, sort, dates and versions; include positive and contrary evidence.

For keyword candidates, capture store, intent, product fit, locale, observed results, demand evidence and uncertainty. Store search evidence is not Google web-search volume. Provider popularity/difficulty scores and revenue/download models are estimates, not audited counts. No exact volume, ranking-weight formula or probability of ranking without supporting data. Missing results are not zero demand. Prefer a short justified shortlist over a fabricated numerical ASO score. Android and iOS reviews may expose different feature or reliability gaps; do not pool them into a single claim without checking the releases.

## Choose practical tactics

### Find a credible search opportunity

Build a candidate vocabulary from the product's actual jobs, visible competitor names and short listing copy, store search suggestions and customer review language. Group terms by intent: core job, specific use case, audience and supported differentiator. Inspect the results for the important phrases in the target storefront. Record which terms expose a real product gap, which return unrelated apps and which are dominated by strong substitutes. Competitor review complaints become positioning ideas only when the app actually solves them.

Choose a primary query and supporting terms that match the job.

- For a small app needing initial discovery, start with relevant specific queries whose results leave a credible opening. A low difficulty score alone is insufficient: check demand evidence and whether the searcher would want this app.
- Keep a competitive phrase when it describes the core job better than any niche alternative. Pair it with a specific use case buyers recognize.
- Keep a recognizable brand in the name. If buyers don’t know the brand yet, draft a name that puts the core job early. Read it aloud and check how it appears in search results.
- On Apple, use the subtitle and private keyword field to cover complementary terms. On Play, state the benefit in the short description and describe the supported tasks in the full description. Record the old and new phrases and their positions in each store.

For example, a calendar that demonstrably prevents missed shared shifts could compare "calendar" with intent such as "shift calendar" or "shared work schedule". These are candidate queries to investigate, not measured opportunities or invented demand. Deliver the chosen query cluster, metadata draft and rejected alternatives with reasons.

Before replacing a term, record the queries that already bring qualified visitors. Replace weak terms first and track installs from search in that storefront. [AppTweak’s iVisa audit](https://www.apptweak.com/en/case-studies/i-visa-downloads) used competitor terms to fill gaps in the US App Store listing. Daily installs from search rose over 140% in three months.

If the product changes, rebuild the list around what customers can do now. [Zupee shifted its Google Play listing](https://www.apptweak.com/en/case-studies/zupee) toward free board games. Organic installs fell about 20% in November, then downloads reached 134% above the October baseline in January. Keep the original baseline when reporting a recovery.

### Make the promise visible

Treat the name, subtitle or short description, and first search-visible assets as one explanation of who the app helps and what it does. Lead with the value proposition and make the real product its proof. Inspect the actual search placement: Apple may show the first one to three screenshots depending on orientation and preview availability; Play placements differ. Use short benefit captions and legible UI, not an unexplained tour of screens. Use customer language without inventing testimonials.

For a simple app, identify one or two distinct core product moments before choosing how many cards to make. A live experience and its useful setup or result may explain the whole product. Reuse those moments with distinct messages where useful; do not invent more features or include Settings, login or splash screens just to fill slots. Show Settings only when that control is a demonstrated buying reason. More screenshots or more distinct screens are not inherently better.

On Apple, more than half of each locale/device screenshot set must visibly show actual app use. Promotional captions, backgrounds and overlays are allowed when they leave the main functionality clear; a tiny decorative phone behind marketing text is not sufficient proof. Two genuine-use cards plus one pure marketing card is a suitable three-card example, not a required layout or approval guarantee. Count every locale/device set separately, including treatments. On Play, apply its own preview-asset and device rules; prioritize actual Android UI early and review graphic/video placements rather than importing Apple's majority rule. See the bundled platform checks for the source and validation details.

If someone cannot explain what the app does after seeing the first screenshot, rewrite its caption and show the action that delivers the benefit. Otherwise, keep the current assets as the control and change one thing at a time. Start with the message, screenshot order or legibility. Measure the change in the store where it will ship.

For Google Play, brief the feature graphic and icon alongside the screenshots. Use a video when motion makes the task easier to understand. Show the Android release and choose categories and tags that describe its actual features.

### Localize for an opportunity

Prioritize a supported locale using relevant demand, current acquisition/usage, competitive gaps and the effort to deliver the experience well. Research how people express the job in that language; translate neither an English keyword list nor a literal tagline on faith. Adapt each store's listing fields, screenshot captions and visible product promise together, with native-language review. Match screenshots to the shipping language and product experience.

Decide explicitly whether to localize the storefront name:

1. Snapshot the current effective listing and supported experience for the exact storefront/language. Separate country, metadata locale and app/voice language. A public API's fallback text does not prove a localization is missing; reconcile supplied console records or store previews before replacing it.
2. Research native job/search phrases and culturally recognizable terminology using the store tools above, reviews and local competitors. Verify that cultural figures, holidays and promises fit this product and market. Literal English wording and a translated competitor title are candidates, not demand evidence.
3. Compare retaining the brand, combining it with a localized functional phrase, and a localized descriptive name. Preserve useful brand recognition and existing query coverage; localize an opaque or generic English phrase when local evidence and readability support it. Explain the choice rather than always retaining English or always putting a keyword first.
4. Audit the fields as a system before deleting any term. On Apple, diff name, subtitle and private keywords, including current ranking phrases dependent on removed words. On Play, diff name and short/full descriptions with their own natural-language rules; there is no private keyword field or universal cross-field deduplication rule. Keep source/date/instrument comparable when evaluating positions.
5. Deliver the chosen name and complementary fields with literal length checks, a before/after query map, native-review needs and a measurement plan. If local demand or brand value is unknown, label the rationale provisional and identify the smallest evidence gap. Judge ranking coverage, conversion, activation and purchase separately.

Compare installs and activation by locale and acquisition source. If one country accounts for most of the growth, check its search terms and traffic mix before extending the change to another market. Recommend the next locale the product can support and explain why.

For each store, verify product-language support, localized assets and the page actually shown. Play custom store listings need their own language configuration/translations. Compare targeted listings within their acquisition audience; different country, keyword or campaign audiences are not randomized controls. A locale can be ready for one platform while the other release still needs product work.

### Worked example: a simple seasonal family app

For the company's Call Santa brief, consider two real moments: the call experience and the supported setup that makes it relevant to the family. Pair them with concise benefit copy; omit Settings filler. An Apple candidate could use those two genuine-use cards followed by a seasonal marketing card. This is a storyboard to validate against approved captures from the actual release, not a claim that those captures exist or that this layout improves conversion. Do not invent video calls, a child's reaction, supported spoken languages or free minutes.

For a French storefront, investigate whether a name using the locally recognizable “Père Noël” and the calling job communicates better than the English phrase “Call Santa”; retaining the brand with a local descriptor is another candidate. Confirm native wording, existing search coverage and the shipping voice experience before recommending final copy. Apply the same decision process to each supported market and to a separately verified Android release if requested. No App Store result or unverified iOS feature supplies a Play claim.

### Connect discovery to the product and launch

Choose a native review-prompt moment after a user has experienced value, such as completing a first useful task; HabitKit's founder used the first completed habit. Explain the proposed trigger and verify platform prompting rules. Address recurring product complaints and draft useful review responses when requested. Do not manufacture reviews, coach friends to insert competitor keywords, or screen sentiment before offering the store review prompt.

Inspect platform quality where evidence is available: iOS stability, activation and retention, and Android crash/ANR signals and Android vitals. Play quality issues can affect visibility as well as conversion. Request supplied console exports or supported authorized access when needed; a public rating is not a substitute for these private metrics. Prioritize repairing a demonstrated product defect before making claims that it is solved.

Inspect actual launch distribution as well as metadata. A founder's "pure ASO" result can include a waitlist, TestFlight users, social mentions, pricing or generous free features. Record these inputs when interpreting search growth. When weak awareness is the bottleneck, propose one reachable distribution route alongside the listing change: an existing audience, a relevant community or an audience-matched creator. Keep this bounded to the user's acquisition question; a full creator campaign is a separate deliverable.

For creator/short-video work, study relevant examples for audience, hook, demonstrated outcome and call to action, then produce an original brief. Connect creator fees and production effort to attributed installs, activation and purchases; views and gross revenue alone cannot establish profit. Apple Ads or Google Ads can support separately authorized discovery or acquisition; spending itself is not evidence of an organic-ranking boost on either store.

## Draft the change

Read [Apple checks](aso-apple.md) and/or [Google Play checks](aso-google.md) for the requested platforms. Write per store and locale:

- A plain-language positioning sentence: audience, job and demonstrable advantage.
- Apple: proposed name, subtitle, private keyword field, opening description and promotional text, with current-to-proposed diffs and rationale.
- Google Play: proposed name, short description, structured full description, category/tag rationale, feature graphic and optional video brief, with current-to-proposed diffs and rationale. No private keyword field or Apple promotional-text field.
- Keep the brand intelligible and explain the shipping product. Avoid keyword stuffing and invented algorithm weights. Give each description section a useful job such as benefits, supported workflow, proof and purchase expectations.
- Screenshot storyboard: intended audience/intent, real screen, message and proof for each asset. Inspect actual captures if available; otherwise label this a brief, not finished screenshots. Evaluate legibility at search-result size. Do not invent screens, awards, ratings or testimonials.
- Localization scope tied to genuine product support and opportunity. Translation is not proof of local demand. Check text expansion, reading direction, screenshots and the actual voice/content experience. Require native-language copy review and inspect RTL assets before publishing Arabic or Hebrew. Do not use unrelated locales merely as extra keyword storage.

## Decide whether a test can finish

1. **Pick one change.** For example, replace the opening screenshot of a shift calendar with a reminder for tomorrow’s shift. Keep the remaining screenshots and copy fixed. Use Apple Product Page Optimization for creative changes. On Google Play, use a graphics experiment for screenshots or a localized experiment for eligible description changes. Check the [Apple](aso-apple.md) or [Play](aso-google.md) rules before choosing a field.
2. **Choose the outcome.** Record the store’s metric, numerator, denominator and attribution window. Pick the smallest improvement worth shipping. Track a downstream action such as adding a shift so the test rewards useful installs.
3. **Check the time available.** Enter the current conversion rate, eligible traffic and desired improvement in the store’s calculator. Start with one control and one variant. Compare the estimated duration with the days left before the next release or seasonal peak.
4. **Set the decision rule before launch.** Write down the end date, minimum exposure, acceptable risk to activation and the result that would justify a rollout. Keep the control if the result is inconclusive. [Phiture saw a Play result reverse](https://phiture.com/asostack/google-play-experiments-a-technical-deep-dive-into-the-new-updates/) after the console first showed a winner. Wait for the planned review before acting on an early lead.

### Example with four weeks left in the season

[Stuart Hall’s 7 Minute Workout](https://stuartkhall.com/posts/app-store-experiment-screenshot-testing/) had 10,943 impressions in a week and a 4.91% conversion rate. Apple estimated 96,923 impressions, about nine weeks, to detect a 10% relative improvement. Detecting 5% would take about 38 weeks.

With that traffic and four weeks left, skip the split test. Show buyers the current opening screenshot and the proposed one. Ask what each promises and what they would do first. Fix misunderstandings before release. Track conversion and activation afterward, marking changes in traffic, campaigns and seasonality alongside the result.

## Return a usable handoff

Give the founder the proposed copy, asset brief, evidence and next test for each store. Rank changes by impact and effort. For each change, say who will make it, why it matters and how to tell whether it worked. If traffic data is missing, name the number needed to estimate test duration. Keep requested tickets in Backlog unless the founder approves execution.

For dual-store work, give both platforms the same deliverables and acceptance checks. Present a comparison of shared positioning versus platform-specific changes, with separate baselines and next tests. Missing access on one store is an explicit gap, not a reason to silently omit its audit or copy the other store's results.

Before handing off: verify identity and locales; inspect current product claims; check field lengths and links; separate observed facts, estimates, anecdotes and proposed tests; include disconfirming evidence; confirm no fabricated analytics or tool calls. Have a separate review check consequential claims when practical.

Research permission does not authorize changing a live listing, starting tests/ads, purchasing tools, submitting releases or posting review replies. Respect the user's actual action approvals. No fake/incentivized reviews or selective review gating. Stop the affected mutation if permission is missing; finish the draft. Do not merge or deploy as a side effect of ASO work.
