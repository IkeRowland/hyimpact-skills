# Collecting and comparing the data

## Dates

- **Default period:** the last full calendar month. Compare it with the calendar month before.
- **Another period:** the same number of days just before it.
- Search data runs two to three days behind. If the period isn't complete yet, use the last day the answer returns, shorten the period before by the same number of days, and say so.
- Always ask with `start` and `end` as dates. `days` counts back from today and doesn't give a calendar month.
- Search days follow Google's clock (US Pacific time), Analytics days follow the property's time zone, and the change log is in UTC. A day at the edge can differ. Say this once, in the sources list.

## Search: how people found the site

Source name in the report: "Google Search Console".

1. `hyimpact/google-gsc-query` with `dimension: total` for the period, then for the period before.
2. `dimension: date` for the period: add the days up to weeks for the weekly bars.
3. `dimension: query` and `dimension: page`, `limit: 10`, for the period and again for the period before. Name a page or search as the reason for a rise or drop only after comparing its rows in both periods: the largest row now isn't always the one that grew. When the total is under about 50 clicks, add `order: impressions`: sorted by clicks, a list of zeros comes back in alphabetical order.
4. Note `range`, `synced_through`, `capped` and `source`. When `capped` is true, write "at least" before sums made from rows.

Search Console leaves rare searches out of the query list, so the queries never add up to the total. Take totals only from `dimension: total`. A day or row with no impressions has position 0: that means no data, not first place. Odd searches (quotation marks, whole sentences) are often automated: list them as they are, and don't build advice on them.

## Visitors and results

Source name: "Google Analytics".

1. `hyimpact/google-ga4-report` with `dimension: total` for both periods: sessions, users, engagement rate, key events.
2. `dimension: channel`, then `dimension: landing_page`, `limit: 10`, for the period.
3. Key events by name: read `key_events` in `hyimpact/google-ga4-status`, then one report per event with `key_event`, five at most.
4. Note `range` and `filtered_to_host`.

**When the report ability says no property is chosen, but `hyimpact/google-get-connection` has `source: site_kit` with `analytics_read`:** the numbers can only be read through `hyimpact/google-insights` (`analytics`), for the last 7, 28 or 90 days. Use `days: 28`, print its own dates in the heading and beside every number ("last 28 days, 3 to 30 Dec"), compare it with the 28 days before that it returns, and never put it in the same table as the period's search numbers. Say that the calendar month isn't available this way.

Analytics counts only visitors its tag could measure. Where a cookie banner asks first, people who refuse are missing or partly counted, so real numbers are higher. Say this once. Clicks in Search Console and sessions in Analytics never match: don't subtract one from the other.

With no key events marked, write "No results are being counted" and name `hyimpact-tracking`. It is not zero results.

## Speed

Source name: "Google PageSpeed Insights".

1. `hyimpact/google-psi-results` with `url: /` and for the top landing page. Use the newest run **dated inside the period**: older runs are in `history`, and the values at the top are only the newest run, which can be from after the period.
2. No run inside the period: `hyimpact/google-psi-run`, `strategy: mobile`, for those two pages at most. It measures today, so print today's date with it, never the period's. It takes up to a minute per page. A site that isn't reachable from the internet can't be tested: that is a gap.
3. Real-visitor values first (they cover the last 28 days, not the period), then the lab score with its date. Say which is which.

| Real visitors, at the 75th percentile | Good | Poor |
|---|---|---|
| Main content shows (LCP) | up to 2.5 s | over 4 s |
| Reaction to a tap (INP) | up to 200 ms | over 500 ms |
| Layout shift (CLS) | up to 0.1 | over 0.25 |

Never compare two single lab scores as if the difference were a trend: they vary from run to run.

## What changed on the site

Source name: "HyIMPACT change log".

1. `hyimpact/agent-audit-log` with `since` set to the first day of the period (`YYYY-MM-DD 00:00:00`) and `limit: 500`. This is the one place a skill reads more of the log than the shared steps allow: a report needs the whole period.
2. Drop entries after the last day. If you got 500 entries and the oldest is later than the first day, the list is incomplete: say from which day it runs. If the oldest is later than the last day, there is no list for this period: write "The log no longer reaches back to this period", never "no changes".
3. **Drop the rows that aren't changes.** Most rows are:
   - `mcp-adapter/...`: the connection itself. Every call has one, also every read, and a real change has its own row besides. Never count these.
   - `portal/...`, `approval/...`, `skills/...` and `rest/...` rows with `/portal/` in the address: talk between the site and the portal.
   - `google/psi-...`: speed tests. Runs started and ended, site notes saved, sign-in and upload links, cache purges, test form entries.
4. Group what is left by `session` (a skill run) first, then by ability, and write it in plain words: "Pages edited (6 times)". The number is how often it was used, not how many pages changed, and a preview counts too. Count only rows with `result` `ok`, or a result that names what was done; put `failed` ones on one line of their own. Other plugins' tools appear under their own prefix.
5. The log says which kind of change was made, not on which page. For more, read the run records in `hyimpact/<domain>/runs/` that carry the same run id, and only state what they say. Leave out page names you can't back up.

The log holds changes made by AI agents through the plugin and through a portal. It doesn't hold work done by hand in WordPress, or plugin and theme updates. Say so under the list. Don't print user names; write "an AI agent" or "the agency through the portal".

Nothing left after step 3 means "No changes by AI agents in this period", not "nothing changed".

## Google updates and site health

`hyimpact/google-insights` works on the last 7, 28 or 90 days, never on a calendar month. Don't take period numbers from it. Apart from the Site Kit case above, use it only for:

- `search.updates` and `search.update_impact`: Google search updates that fell in the period. Mention one only with its dates, as something that happened at the same time, not as the cause.
- `health`: warnings worth a line under "What to do next".

## Comparing

- **Change** = (now - before) / before, as a whole percentage. Clicks 412, before 388: +6%.
- **Different number of days** in the two periods: compare the average per day and say "per day" once.
- **Small numbers:** when the number before is under 50, show both numbers and no percentage.
- **Before is zero or missing:** write "new" only when zero was measured; write "no data" when it wasn't.
- **Rates** (click rate, engagement rate): the difference in points, "3.1% to 3.6%, +0.5 points".
- **Position:** lower is better. "8.4 to 7.1, better by 1.3".
- A change within 5% is "about the same".
- One period against another shows a difference, not a trend. Say so if the user reads more into it, and remember seasons and holidays.
