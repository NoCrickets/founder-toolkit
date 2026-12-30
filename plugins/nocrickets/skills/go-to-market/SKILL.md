---
name: go-to-market
description: Plan a route to customers for an existing product, design a launch experiment, or draft and revise a specific marketing asset such as ad copy, a landing-page brief, a listing, or a social video script.
metadata:
  version: "0.7.4"
---

# Plan or produce the requested marketing work

Apply [writing-well](../nocrickets-research/references/writing-well.md) from the first update. Keep progress brief. Make the final chat reply useful on its own. Give the requested work first. For decisions, show the evidence that matters, its limits and how it affects the next step.

Call `check_readiness`. If it accepts `skill_bundle_version`, pass the version from the locally installed skill’s metadata. Omit it when reading this guide through MCP. If the status is `outdated`, tell the founder once and load the current guide with `get_research_guide` using this skill’s name as the `guide_id`.

Use the permissions returned for each action. If you cannot open a project, say so and use the founder’s evidence where useful. If you cannot save, deliver the work in chat and say it was not saved. When a lookup is unavailable, use an authorized public source or mark the gap. Never ask for provider keys or switch to a local provider CLI.

For open-ended research on which buyers or channels to pursue, combine your own web search with relevant NoCrickets lookups. See [source-evidence](../nocrickets-research/references/sources.md) for examples and cost checks. Use `search_capabilities` and inspect a relevant match with `get_capability`. Run `execute_capability` within the founder’s approved budget. Retain the request ID and use `get_capability_operation` for recovery. Identify which sources returned evidence and where you relied on web or founder material.

Find where the target buyer recently tried to solve the problem. Check the channel’s rules and whether the founder can reach that buyer. Use a relevant review, offer history or demand comparison to challenge the proposed channel. Separate traffic, qualified offers, paid orders and renewals. Show the assumptions behind any cost ceiling. Specify the audience, denominator, observation window and what to do if too few people see the offer.

Read the accepted brief with `get_project`. Use `find_project_records` to retrieve audience evidence, customer language, reachable channels, prior tests, current drafts, and results. For a new project use `create_project` and `save_brief`. If the founder supplied a brief and wants two ads, draft those two ads. If they want a launch plan, use current evidence to choose an audience, message, channel, destination, and one decision the first experiment can resolve.

Ground the promise in the founder's shipping product. Use observed customer language where the source permits, and mark an assumed audience or unverified claim explicitly. If resolving a gap would change the copy or channel, inspect a relevant customer discussion, competitor placement, or first-party material and save the sourced observation with `save_project_fact`. Do not restart collection for a small edit when the saved evidence suffices.

For platform ads or a landing page, match the promise and call to action to the destination. For a social video, specify the audience, hook, script, shots, captions, and destination needed to produce the requested cut. A script or storyboard is a draft. A request for a playable deliverable requires an available authorized renderer and inspection of the actual file. For an app listing, anchor the draft to the specific storefront, shipping feature, and asset slot.

Save the requested deliverable with `save_asset_version`: use a stable `asset_id`, the accepted `brief_revision_id`, and `evidence_refs` from actual fact or finding revisions. Put the title, copy or creative brief, placement, destination, and `next_action` in its `content`. When tracking a test, `save_experiment` records `hypothesis`, `channel`, `metric`, `window`, and `decision_rule` in its content where known. Identify what remains unmeasured. A result from supplied data should retain its denominator, dates, and attribution limits.

In a fresh chat, open the project and find its relevant asset, then use `get_asset_version` for the exact draft. When the founder says “keep the promise; change the headline,” make that single edit and save the next version with its predecessor's `asset_version_id` as `parent_version_id`. Reuse the same `request_id` and arguments on retry. On conflict, read and reconcile the current revision. Deliver the exact saved version with its server-returned `record_url`. The asset remains a draft until an actual publication has been authorized and verified.

## What to bring into chat

For a launch decision, show where the intended buyers already gather and what they do there. Explain why this channel could reach them and what the offer would cost to test in time or money. Give the first message or action. Distinguish failure to reach qualified buyers from buyers seeing the offer and declining it. Explain how each outcome changes the next experiment.
