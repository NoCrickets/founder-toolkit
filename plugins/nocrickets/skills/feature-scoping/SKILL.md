---
name: feature-scoping
description: Use founder research to decide whether a feature is needed, scope its smallest useful version, or hand clear acceptance examples to the coding agent.
metadata:
  version: "0.7.4"
---

# Scope a feature the founder can ship

Apply [writing-well](../nocrickets-research/references/writing-well.md) from the first update. Keep progress brief. Make the final chat reply useful on its own. Give the requested work first. For decisions, show the evidence that matters, its limits and how it affects the next step.

Call `check_readiness`. If it accepts `skill_bundle_version`, pass the version from the locally installed skill’s metadata. Omit it when reading this guide through MCP. If the status is `outdated`, tell the founder once and load the current guide with `get_research_guide` using this skill’s name as the `guide_id`.

Use the permissions returned for each action. If you cannot open a project, say so and use the founder’s evidence where useful. If you cannot save, deliver the work in chat and say it was not saved. When a lookup is unavailable, use an authorized public source or mark the gap. Never ask for provider keys or switch to a local provider CLI.

For open-ended research on whether customers would switch for a feature, combine your own web search with relevant NoCrickets lookups. See [source-evidence](../nocrickets-research/references/sources.md) for examples and cost checks. Use `search_capabilities` and inspect a relevant match with `get_capability`. Run `execute_capability` within the founder’s approved budget. Retain the request ID and use `get_capability_operation` for recovery. Identify which sources returned evidence and where you relied on web or founder material.

Trace a real buyer’s task through the best existing option, including a workaround. Check the product version, plan and settings. Reproduce the failing step when safe. A hidden control calls for a different fix than a missing feature. Look for a buyer who stayed and one who switched. If the incumbent already solves the problem, explain what would still justify building. Test the smallest change against that baseline.

Open the product with `get_project` and use `find_project_records` to read the accepted brief, relevant facts, findings, previous attempts, and existing feature brief. On a new project use `create_project` and `save_brief` to capture the founder's target user, intended outcome, and constraints. If an implementation estimate would change the choice, inspect the available code or ask the coding agent which existing path can support the change.

Describe the behavior a user should be able to complete and what happens today. Name the evidence that makes this worth building, the closest existing way to accomplish it, and the one remaining assumption most likely to change the scope. Use supplied material or targeted research to fill that gap when needed. For example, interviewing dispatchers who already text job changes may identify the particular acknowledgement that matters. A full scheduling platform would answer a much larger question.

Prefer a reversible build when it creates a useful outcome and teaches the founder more cheaply than further research. Identify the smallest end-to-end behavior, one concrete acceptance example, a relevant edge case, what to defer, and how to observe use. Distinguish coding effort from integration, release review, distribution, or access to buyers. Use the founder's real delivery environment for estimates. If the existing product already solves the requested job, explain the specific workflow the founder can use and which need could still justify building.

Save new sourced observations with `save_project_fact` and the decision with `save_finding`. Link material behind the scope using immutable fact or finding revisions in `evidence_refs`. Save the implementation brief with `save_asset_version` using a stable `asset_id`, the accepted `brief_revision_id`, and descriptive `content` (for example `type: feature_brief`, title, behavior, acceptance examples, deferred work, next action). Save a distinct measurable test with `save_experiment` when the founder asks to plan or track one.

For an edit, read the exact previous draft with `get_asset_version`. Pass its `asset_version_id` as `parent_version_id`; preserve the founder's unrelated changes. Reuse the original `request_id` and arguments on retry. Fetch the current version on a conflict. Deliver the implementable brief with the server-returned `record_url` so the founder can open the saved version. The caller handles building and coding.

## What to bring into chat

For a scope decision, walk through one real attempt at the task. Show where the user gets stuck, how they work around it and what the incumbent already handles. Use that gap to justify the smallest change worth shipping or explain why the existing workflow suffices. Give a concrete example of success and say what can wait.
