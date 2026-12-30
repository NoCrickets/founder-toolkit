---
name: app-store-optimization
description: Research and improve Apple App Store and Google Play discovery, listing conversion and localization. Use for ASO audits, launches, competitor research, metadata, creative briefs and listing experiments on either or both stores.
metadata:
  version: "0.7.4"
---

# App Store optimization

Apply [writing-well](../nocrickets-research/references/writing-well.md) from the first update. Keep progress brief. Make the final chat reply useful on its own. Give the requested work first. For decisions, show the evidence that matters, its limits and how it affects the next step.

Call `check_readiness`. If it accepts `skill_bundle_version`, pass the version from the locally installed skill’s metadata. Omit it when reading this guide through MCP. If the status is `outdated`, tell the founder once and load the current guide with `get_research_guide` using this skill’s name as the `guide_id`.

Open the founder’s project with `get_project` if authorized. Reuse the current brief, product facts, store identities and prior experiments. If project access is unavailable, work from supplied evidence and state what remains unverified.

Read the [ASO workflow](../nocrickets-research/references/aso.md) and the [store research examples](../nocrickets-research/references/app-research.md). Apply the [Apple checks](../nocrickets-research/references/aso-apple.md) or [Google Play checks](../nocrickets-research/references/aso-google.md) to each requested store. Tools-only clients can call `get_research_guide` for `aso-workflow`, `app-research`, `aso-apple-checks` and `aso-google-checks`.

For an open-ended audit, use your own web search alongside NoCrickets store data. Check current competitor pricing, release notes and firsthand accounts of switching. Test those leads against the exact storefront’s listings, reviews and rankings with capabilities such as `search_apps`, `get_app_details` and `get_app_reviews`. For a narrow copy edit, reuse current evidence. See [source-evidence](../nocrickets-research/references/sources.md) for how to combine sources and handle gaps.

For a live app, match the listing URL, publisher and stable store ID before comparing names. Start with terms in the current title and subtitle, distinctive features and known placements. Check those queries alongside proposed terms in the same storefront. Keep a valuable existing placement as a control. If identity or coverage remains unclear, make the edit conditional. A missing result in the first page cannot establish that the app never ranks.

Use `search_capabilities` and `get_capability` to select the lookup that could change the recommendation. Use that schema and stay within the founder’s approved budget when calling `execute_capability`. Retain each request ID and recover interrupted requests with `get_capability_operation`. Web keyword volume cannot establish store demand.

For each store and locale, deliver an evidence summary, listing copy, an asset brief and the next measurable test. Identify which lookups produced evidence and where you relied on supplied data or the web. Save observations with `save_project_fact`, conclusions with `save_finding`, drafts with `save_asset_version` and a proposed test with `save_experiment` when authorized. Link the evidence revisions. Leave publishing, ad spend and live experiments to a separately authorized action.

## What to bring into chat

For a listing decision, connect search intent to the shipping product. Compare the relevant terms, current placement and competing listings in the same store and locale. Identify any ranking worth protecting. Explain which words or assets to change, show the proposed edit and name the measure that would justify keeping it. Label modeled demand and call out any missing baseline.
