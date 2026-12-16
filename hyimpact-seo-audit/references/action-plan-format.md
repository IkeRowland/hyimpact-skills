# Scoring, report layout and action plan

## Score each finding

Give each finding three ratings from 1 to 3:

- **Impact:** 3 = stops indexing or ranking of key pages, 2 = hurts rankings or clicks, 1 = polish.
- **Reach:** 3 = site-wide or a top 10 page by clicks, 2 = several pages or a key page, 1 = one minor page.
- **Effort:** 1 = one setting or field, 2 = a few pages or a small content change, 3 = a build, content or developer job.

**Priority = Impact × Reach ÷ Effort**, rounded to one decimal. Order the action plan by severity first, then priority. Say in one line why the top item is first.

## Report layout (`SEO-AUDIT-<YYYY-MM-DD>.md`)

```markdown
# SEO audit: <domain>

- **Date:** <YYYY-MM-DD>
- **Site:** <site URL> · SEO plugin: <name> · Builder: <name>
- **Coverage:** site-wide settings in full; <n> of <total> pages audited page by page (<how they were chosen>)
- **Search data:** <Search Console, <start> to <end>> or <not connected>
- **Changes made:** none (read-only audit)

## Summary

<Three to five plain sentences: the state of the site, the biggest risk, the quickest wins.>

| Critical | High | Medium | Low |
|---|---|---|---|
| <n> | <n> | <n> | <n> |

## Findings

### Critical

| # | Finding | Where | Evidence | Fix |
|---|---|---|---|---|
| C1 | <what is wrong, in plain words> | <pages, or "site-wide"> | <ability; label (settings, content, lab, field, search-console, inference)> | <the fix, and the plugin ability or screen that makes it> |

### High
### Medium
### Low

## Not run

| Check | Why |
|---|---|

## Search Console

<Totals and change, top pages and queries with their findings, indexing problems; every number with "Search Console, <start> to <end>". Or the "Not connected" sentence.>

## Action plan
```

## Action plan (appended to the audit file)

Use exactly this shape so a fixing skill, or the plugin's built-in `seo-implement-action-plan` skill, can work through it in order.

```markdown
## Action plan

Work top to bottom. Each item is one change set; verify it before the next.

### Critical

1. **<Short title>** (from C1) · Priority <score> · Effort <1-3>
   - **Where:** <pages or site-wide, with URLs or post ids>
   - **Do:** <the change, in one or two sentences>
   - **With:** `<plugin ability>` or <WordPress screen>
   - **Check:** <how to confirm it worked, for example `seo-get-head` shows the new title>

### High
### Medium
### Low
```

In **With**, name only abilities that discovery listed, spelled exactly as listed, or a WordPress screen. Leave out a severity heading that has no items. Number items across the whole plan (1, 2, 3...), not per severity.
