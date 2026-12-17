# Planning content

## Search Console

Read search data only through the plugin's Search Console abilities. The plugin knows where the site's Google data comes from: HyIMPACT's own Google connection, or Google Site Kit (read-only). Never read Google any other way, and never set up or change the Google connection while planning.

1. Call `hyimpact/google-gsc-status`. Note its `source`. If `connection` isn't `connected` or there is no `property`, plan without search data (SKILL.md, plan step 2) and say so at the top of the plan.
2. **Queries.** `hyimpact/google-gsc-query` with `dimension: query`, `days: 90`, `order: impressions`, `limit: 250`. Note the `range` and `synced_through` it reports.
3. **Pages.** The same with `dimension: page`, `limit: 100`.
4. **Query and page together** (which page answers which query): only when live queries work, `live: true` with `dimensions: ["query", "page"]`, `days: 90`, `limit: 500`. If it errors, match queries to pages by topic and say "matched by topic, not by Search Console" in the plan.
5. **Change.** `hyimpact/google-insights` with `days: 90` for pages whose clicks fell against the period before.
6. **Errors.** If a call answers an error (for example Site Kit refusing the connected user), mark that part "not run", quote the reason in the plan and carry on with what you have.

Every number in the plan names "Search Console, <start> to <end>".

## Finding opportunities

| Opportunity | Signal | Action |
|---|---|---|
| Striking distance | A query with at least 50 impressions and an average position of 8 to 30 | Rewrite or expand the page that ranks for it, or write the missing article if none matches |
| Low click rate | A page in positions 1 to 7 with a click rate under half of what its position usually gets (about 10% in position 3, 5% in position 6) | Rewrite its SEO title and description, answer the query in the first paragraph |
| Unanswered question | Queries that start with how, what, why, when, can, does, or that end in a question, with impressions and no page that answers them | New article |
| Competing pages | Two of the site's pages appear for the same query and neither ranks in the top 5 | Merge into one and redirect the other (hand the redirect to `hyimpact-site-architecture`) |
| Falling page | Clicks down more than 30% against the period before, at least 20 clicks before | Refresh (SKILL.md, refresh process) |
| Topic gap | A service, product or audience question in the site brief with no page about it | New article (evidence: the site brief, not search data) |

Leave out queries that are the brand's own name, and queries the site can't honestly answer.

When Search Console has fewer than 100 impressions in 90 days, say the data is too thin to rank by and plan mostly from topic gaps and the user's topics.

## Ranking

Rank by expected effect, then effort:

- **Effect:** high when the query has the most impressions in the plan, matches a service or product the business sells, or the page already ranks in the top 20; low when the intent doesn't match anything the business offers.
- **Effort:** low for a title and description rewrite, medium for expanding an existing page, high for a new article that needs sources only the business has.

## Plan layout

```markdown
# Content plan: <site name>

Date: <YYYY-MM-DD> · Evidence: Search Console, <start> to <end> (<source>) | Site content and your topics (no Google connection)

## Summary
Three sentences: what people search for, where the site already shows up, what to write first.

## Opportunities
| # | Topic | Type | Target query | Evidence | Existing page | Effect | Effort |
|---|---|---|---|---|---|---|---|

## What the site already covers
Short list of existing posts and pages by topic, so nothing is written twice.

## Not run
Any check that didn't run, with the reason.

## Published
| Date | Article | URL | Status |
|---|---|---|---|
```

Evidence is the number and its source (for example "1,240 impressions, position 14.2, Search Console 2026-09-18 to 2026-12-16") or "site brief" or "your topic".
