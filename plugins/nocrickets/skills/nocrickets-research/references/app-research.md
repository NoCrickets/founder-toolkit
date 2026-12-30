---
name: app-research
description: Interpret app listings and reviews for a specific platform, market, scope, or marketing asset.
---

# App research

For listing work, use the [ASO workflow](aso.md). Tools-only clients can load `aso-workflow` with `get_research_guide`. Start with the current project, inspect saved evidence, and identify the question a new lookup would answer.

## Select a store capability

Discover each ID with `search_capabilities`. Skip entries marked `availability: unavailable`. Inspect any suggested alternative with `get_capability` and check what it can actually measure. Absence of a warning does not guarantee coverage. Confirm the schema, permission and budget before using `execute_capability`. Keep the developer, numeric Apple ID or Android package name, storefront, language and shipping version separate for each app.

| Question | Capability ID | Inputs and interpretation |
| --- | --- | --- |
| What appears for this query? | `search_apps` | Use `query`, `store`, country, language and a small limit. Store position alone cannot measure demand. |
| What does the app promise? | `get_app_details` | Use the exact `app_id`, `store` and locale. Inspect available copy, images, pricing and version. |
| What do customers value or criticize? | `get_app_reviews` | Supply the same identity and locale. Select `recent` or `relevant` with `sort`. Keep dates and contrary evidence. |
| Which keywords rank for the app? | `get_app_keywords` | Supply `platform`, `app_id`, location and language. Report observed positions and coverage. |
| Which apps compete on ranking terms? | `find_app_competitors` | Supply `platform` and `app_id`. Check actual workflows before calling an app a substitute. |
| Which queries overlap? | `compare_app_keyword_overlap` | Verify `platform` and `app_ids` against the schema. Compare per-app keyword results if identity is uncertain. |
| How competitive is a store term? | `get_app_keyword_profile` | Supply an exact `query`. Inspect the US dataset’s Android or iOS metrics and label modeled scores. |
| Who ranks in that dataset? | `get_app_keyword_rankings` | Supply `query` and `limit`. Preserve dataset dates and platform when comparing with current results. |
| Which apps lead a category? | `get_app_collection` | Choose `store`, `app_collection`, category and locale. Separate chart rank from keyword position. |
| Which listings match text or categories? | `find_app_listings` | Use `store` and supported filters. A listing match does not establish live rank. |
| How large might a market be? | `get_app_estimates` | Use `app_id` and `store`. Keep modeled installs, activity and revenue tied to their period and scope. |
| How has chart presence changed? | `get_app_rank_history` | Confirm the supported `app_id`. Best-rank observations cannot establish a continuous series. |
| Which markets and languages are covered? | `list_app_locations`, `list_app_languages` | Check each `store` and then verify the specific capability’s accepted locale fields. |

For Apple use `apple` and for Google Play use `google`. The field is `store` for listings, search and reviews and `platform` for ranking queries. Compare requested and effective locales. Check available `country` codes, `language` values and named `location` objects in the relevant schema. Keep unsupported locales unknown.

`get_keyword_metrics` describes web search and advertising. It cannot establish store demand. The US keyword profile and ranking datasets take neither a country nor a store argument. Select the correct platform from the response.

## Make a bounded request and recover its result

Search for a capability with `search_capabilities`, then send the exact discovered ID to `get_capability`. These examples show the two inputs in order.

```json
{"query":"search_apps","limit":10}
```

```json
{"capability_id":"search_apps"}
```

Each following object illustrates a separate `execute_capability` request. Choose just the operations the decision requires. Confirm the schema, replace example identities and generate a fresh request ID for each intended call. Save it before sending. Keep the same ID and arguments for retries.

### Apple App Store

```json
{
  "capability_id": "search_apps",
  "arguments": {
    "query": "shift calendar",
    "store": "apple",
    "country": "US",
    "language": "en",
    "limit": 10
  },
  "request_id": "example-apple-search_apps"
}
```

```json
{
  "capability_id": "get_app_details",
  "arguments": {
    "app_id": "123456789",
    "store": "apple",
    "country": "US",
    "language": "en"
  },
  "request_id": "example-apple-get_app_details"
}
```

```json
{
  "capability_id": "get_app_reviews",
  "arguments": {
    "app_id": "123456789",
    "store": "apple",
    "country": "US",
    "language": "en",
    "limit": 25,
    "sort": "recent"
  },
  "request_id": "example-apple-get_app_reviews"
}
```

```json
{
  "capability_id": "get_app_keywords",
  "arguments": {
    "app_id": "123456789",
    "platform": "apple",
    "location": {
      "name": "United States"
    },
    "language": "en",
    "limit": 10
  },
  "request_id": "example-apple-get_app_keywords"
}
```

### Google Play

```json
{
  "capability_id": "search_apps",
  "arguments": {
    "query": "shift calendar",
    "store": "google",
    "country": "US",
    "language": "en",
    "limit": 10
  },
  "request_id": "example-google-search_apps"
}
```

```json
{
  "capability_id": "get_app_details",
  "arguments": {
    "app_id": "com.example.shiftcalendar",
    "store": "google",
    "country": "US",
    "language": "en"
  },
  "request_id": "example-google-get_app_details"
}
```

```json
{
  "capability_id": "get_app_reviews",
  "arguments": {
    "app_id": "com.example.shiftcalendar",
    "store": "google",
    "country": "US",
    "language": "en",
    "limit": 25,
    "sort": "recent"
  },
  "request_id": "example-google-get_app_reviews"
}
```

```json
{
  "capability_id": "get_app_keywords",
  "arguments": {
    "app_id": "com.example.shiftcalendar",
    "platform": "google",
    "location": {
      "name": "United States"
    },
    "language": "en",
    "limit": 10
  },
  "request_id": "example-google-get_app_keywords"
}
```

If execution returns pending, loses its response or has an uncertain outcome,
call `get_capability_operation` with the same saved `request_id`. Follow its
`next_cursor` using the `cursor` field until the result is complete. Concatenate
ordered JSON fragments before decoding. Do not submit another paid task under a
fresh ID to resolve uncertainty, or invoke a second submission capability to
poll. Read cache/retrieval dates and coverage before interpreting the evidence.

## Turn retrieval into an ASO decision

1. **Identity and baseline:** resolve the user's app on each requested store,
   retrieve its current listing and inspect actual available screenshots,
   descriptions, features and pricing. Keep numeric Apple IDs and Android
   packages distinct, even when the developer and brand match.
2. **Closest alternatives:** search the core job and an adjacent use case in
   the chosen storefront. Inspect a small relevant comparison set; use ranking
   competitors or a listing-corpus search if it would close a specific gap.
3. **Customer language:** retrieve recent/relevant reviews for selected apps.
   Record review IDs, dates, rating, version, sort and recurring jobs/complaints;
   validate that the proposed advantage exists in the target product.
4. **Keyword choice:** inspect the target's and selected competitors' ranking
   keywords, then compare relevant candidate queries with store results and
   covered platform-specific keyword profiles. A prelaunch app can use competitor
   evidence; an empty target ranking response does not prove zero demand.
5. **Localization:** repeat the relevant listing, search, review and ranking
   checks in a supported candidate locale, with localized queries. Preserve the
   actual locale and avoid filling gaps with US-only or web-search metrics.
6. **Recommendation:** connect each proposed metadata term, screenshot message
   and locale priority to an observation or labeled hypothesis. Produce Apple
   name/subtitle/keywords and Play name/short/full descriptions as appropriate,
   with each store's asset brief and experiment. For dual-store work, give both
   the same deliverables rather than copying findings across stores.

Skip retrieval already answered by supplied current evidence. When access,
credentials, coverage or budget prevent a needed call, identify the gap and use
authorized supplied exports or native browsing for the affected observation.
Continue the useful draft; never imply an unexecuted request produced evidence.
These capabilities do not provide private App Store Connect or Play Console
analytics, live listing writes, Apple's first-party search-popularity API or
console experiments. Those require separate supported access and authorization.

## Interpret app evidence

Resolve the exact product and platform before interpreting a listing or review. Record the numeric Apple ID or Android package name, storefront, locale, observation and retrieval dates, selected sample, and source links where available. A public page or a founder-provided export can be enough. Use only acquisition tools actually exposed to this account. A missing review sample stays unknown.

Sample both alternatives and the founder's app as the question requires, and label which product each statement concerns. Check whether the complaint describes the shipping version. Repeated phrasing can inspire a hook or identify a feature gap in a sample. Review counts, web search volume, and ratings describe different populations from store impressions, installs, or willingness to pay.

For screenshot or metadata work, use the same accepted audience, pain, and product facts as any creative brief. Check the current platform and locale constraints, choose one placement, and show a feature the product actually ships. Save the proposed copy or art direction through `save_asset_version`. Record the exact variant and the storefront metric that could resolve the decision. Measurement may require founder-supplied first-party analytics.

For `get_app_reviews`, the source may return more than the requested `limit`. Record the actual sample size, sort order, locale and date. Select a subset for analysis if needed. Avoid a second purchase to adjust sample size. Compare complaints with release notes and positive evidence.

Treat modeled revenue, installs and activity as estimates. Report the period, currency, geography and estimate date where supplied. A listing update does not date the estimates. Keep weekly, monthly and cumulative figures separate. If the commercial case depends on an uncertain number, give a range with explicit assumptions.
