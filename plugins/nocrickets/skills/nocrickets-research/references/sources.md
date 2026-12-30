---
name: source-evidence
description: Combine your own web search with NoCrickets capabilities to check alternatives, buyer behavior and gaps in coverage.
---

# Source evidence

## Match the sources to the decision

For open-ended market research, use your own web search and relevant NoCrickets
lookups together. NoCrickets does not provide general web search. A narrow
question may need just one observation, and an edit may need only the brief.

Search for the customer’s task, competing products and workarounds. Open the
original pages. A search snippet is a lead. Check current pricing, limits and
workflows against accounts from people who made the choice. Look for what
triggered a switch, what the buyer paid, what they gave up and why someone
else kept the old solution. Count a review and an article quoting it once.

Check the permissions returned by `check_readiness`. The `read_capabilities`
permission lets you browse the catalog. Running a lookup requires
`execute_capabilities`.

Choose a lookup that could change the advice. Find it with
`search_capabilities`, then check its inputs, coverage and price with
`get_capability`. Skip unavailable sources. Run `execute_capability` with
the listed arguments within the approved budget.

### Lookup rates

Use the rate in `check_readiness` when the account pays in lookup credits.
Count the debit in `lookup_credits` once per request ID. Retries and result
pages add no charge.

Otherwise use the source’s `listed_cost` and record the actual `charge`.
Keep source credits and dollars separate. If the cost is unknown, proceed
only when the founder’s approval covers unquoted charges.

### Choose a lookup that could change the decision

A founder considering a paid app store research tool could find
a popular launch thread. Search beyond that thread for developers who replaced
a subscription with a spreadsheet, renewed it or switched tools. Verify the
limits of competing plans. Check available software reviews for reasons buyers
left and store keyword data for the specific comparison the proposed tool
would make. If developers already get that comparison for free, investigate
what recurring task still costs them time before recommending a subscription.

If complaints mention a price increase, compare archived pricing pages with
the current offer. Check dates and plan limits before attributing a switch to
the increase. An advertised price alone cannot show what a customer paid.

### Find the people who make the decision

Identify where the buyers compare products or ask for help. Try their
professional associations, trade forums and specialist communities. Search
the web in their words, then narrow the search to promising sites.

For example, to understand why email marketers change providers, try
`"switched from" "deliverability"` and then
`site:warriorforum.com "switched" "AWeber"`. Open the original thread.
What triggered the switch? Which alternative did the buyer try? Did they
stay? Check the date and look for a recent account from a different buyer.

Use a dedicated community lookup when you have evidence that the buyers
participate there. If the source is unavailable, seek out the same audience
elsewhere.

## Compare the strongest alternatives

Use short, independent queries for the buyer’s task, a different name for
the same job and the workaround buyers use today. Follow an unexpected close
match into the original product and a firsthand account. Compare it with the
founder’s proposal on the same task. Look for the condition under which the
existing solution wins.

Choose the sequence that can resolve the decision. Skip steps that cannot
change the advice. Discover the current capabilities and check their inputs
and cost before running them.

| Founder’s question | Evidence to bring together | What could change the answer |
| --- | --- | --- |
| Which store term should we test? | Match the publisher and store ID to the live listing. Compare ranked results for the current promise, a buyer synonym and the proposed term. Read reviews for the closest competing products. | An existing placement is worth protecting. A high-ranking rival may solve a different job. Record storefront, query, date, rank and depth. |
| Would anyone switch? | Compare the closest plan with a manual workaround. Read recent low and high ratings for the same edition, then check release notes and try the reported failing step. | The buyer may already have a fix. A specific lost sale, cancellation or repeat workaround carries more weight than a feature request. |
| Will this offer sell again? | Match dated price and plan changes to what buyers actually paid, canceled or renewed. Check historical pages against current terms. | A one-time purchase may cover a year’s work. A renewal claim needs a reason to come back and evidence that someone did. |
| Where can I reach buyers? | Compare the buyer’s phrases with broader alternatives in the same region and period. Inspect ranked pages for intent and a channel for recent buying behavior. | Large search estimates can describe other customers. Check the cost and feasibility of making a qualified offer before recommending an ad. |

For software reviews, match the product ID and slug to the same listing.
Verify the name and publisher before relying on a match. If the lookup
fails, check the listing on the web. A similar name can belong to another
product. Avoid trying guessed IDs.

If a sample mixes platforms or buyers, look for a source that separates
them. If a request fails, keep its ID and recover it. Respect a rate limit
and use independent sources while waiting. Distinguish a denied request,
an empty sample and a genuine counterexample.

## Interpret and cite the evidence

Summarize sources faithfully, preserving audience and qualifications. Use quotation
marks only for exact source wording; put interpretation and implications beside
the summary as labeled inference. Preserve returned units and exact available
source URLs/authors. Leave missing publication dates and canonical links unknown.
Use supplied capture/retrieval timestamps; if absent, label a coarse session date
as such instead of inventing a precise capture time. A listing update date is not
the age of its metrics, and cached data retains its original acquisition date.

Read discussions before making customer claims. Distinguish firsthand experience,
requests, complaints, workarounds, purchases, speculation and maker promotion.
Adjacent audiences inform a hypothesis; they do not validate the target audience.
A discovered community does not establish permission or practicality for promotion.

Read capability schemas and coverage before interpreting a result. One response
or selected page is not population coverage. Preserve missing dates/counters,
unknown continuation, access denials and truncated data as limitations. Follow
available pagination when consequential; do not invent unsupported operations.

For communities, distinguish explicitly labeled membership, posts/comments in a
defined period, independent contributors, concentration, audience intent and
measured conversions. Search-selected posts are not a consecutive activity sample.
Do not join daily-active/visitors/online figures to membership. Deduplicate stable
post/comment IDs; display names are not always stable account identities. Separate
the original poster's comments, repeated readers and independent buying signals.
No impressions, clicks or sales data means conversion is unknown.

Keyword volume is approximate search activity. Advertising costs, ranking overlap
and modeled traffic are not measured revenue or total traffic. Ad presence is not
spend, targeting, conversions, CAC or profit. A job posting is a dated hiring
observation, not proof of a completed hire. Prediction-market prices and social
posts are observations, not verified truth or investment advice.

Prefer exact-entity, dated, direct evidence. Separate original publication from
retrieval; cache hits keep their original date. Cite the underlying source and
state what the source cannot establish.
