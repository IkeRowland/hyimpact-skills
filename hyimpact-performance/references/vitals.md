# Core Web Vitals: thresholds, causes and ranking

## Thresholds (75th percentile of page loads)

| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| LCP (Largest Contentful Paint: when the main content shows) | ≤ 2.5 s | 2.5 to 4.0 s | > 4.0 s |
| INP (Interaction to Next Paint: how fast the page reacts to a tap or click) | ≤ 200 ms | 200 to 500 ms | > 500 ms |
| CLS (Cumulative Layout Shift: how much the page jumps) | ≤ 0.1 | 0.1 to 0.25 | > 0.25 |

Supporting metrics, not Core Web Vitals: TTFB (server response, good ≤ 0.8 s), FCP (first content, good ≤ 1.8 s), TBT (lab only, a hint for INP, good ≤ 200 ms).

A page passes when all three Core Web Vitals are good for real visitors. Lab scores (0 to 100) are not Core Web Vitals; report them only as context.

## Evidence labels

| Label | Means |
|---|---|
| field, page | Real visitors (CrUX) for this page, last 28 days |
| field, origin | Real visitors for the whole site, when the page has too few visits of its own |
| lab | One simulated load (PageSpeed's lab test): repeatable, but not what visitors get |
| settings | The site's cache and optimization settings |
| inference | Your reading of the evidence; say what it rests on |

Field data decides whether a page passes. Lab data explains why, and measures a fix right away. Small sites often have no field data at all (neither page nor origin): then report lab values only, say why, and don't call a page "passing" or "failing" for real visitors.

## Causes to look for

**LCP**

- The LCP element is an image that is lazy-loaded, not preloaded, oversized, or not in a modern format (WebP or AVIF).
- Slow server response (TTFB over 0.8 s): no page cache, slow host.
- Render-blocking CSS and JavaScript; web fonts without `font-display: swap`.
- The LCP element is text in a slider or added by a script late.
- The LCP element is text (a heading or paragraph): an image preload won't help. Look at render-blocking CSS and JavaScript, web fonts and server response instead.

**CLS**

- Images, videos, iframes and ads without width and height.
- Fonts swapping in with different sizes.
- Banners, cookie notices or content inserted above existing content.

**INP**

- Long JavaScript tasks (high TBT in the lab): heavy page builder scripts, sliders, chat widgets, tag managers and third-party scripts.
- Large page size (many DOM elements).

Name the element from the run's LCP element or layout-shift list where it has one. If no cause is found, say "cause not found" and what you checked.

## Rank the fixes

Rate each fix:

- **Effect:** 3 = moves a failing metric to good on key pages, 2 = improves a failing metric, 1 = small or only lab.
- **Effort:** 1 = one setting, 2 = several pages or settings, 3 = development or hosting work.

**Priority = Effect × number of affected key pages ÷ Effort.** Order by priority. Fixes that address field failures come before lab-only gains.

## Report layout (`PERFORMANCE-<YYYY-MM-DD>.md`)

```markdown
# Speed and Core Web Vitals: <domain>

- **Date:** <YYYY-MM-DD> · **Device:** <mobile | desktop | both> · **Pages:** <list>
- **Stack:** <cache plugin> · <builder> · <PageSpeed runs: site key | through HyIMPACT>

## Summary

<Three to five plain sentences: which pages fail for real visitors, the main causes, the top fix.>

## Core Web Vitals

| Page | LCP | INP | CLS | Passes | Evidence |
|---|---|---|---|---|---|
| / | 3.1 s (needs improvement) | 180 ms (good) | 0.02 (good) | no | field, page, 28 days to <date> |

## Causes

| # | Page | Metric | Cause | Evidence |
|---|---|---|---|---|

## Fixes, ranked

| # | Fix | Pages | Effect | Effort | Priority | Who |
|---|---|---|---|---|---|---|
| 1 | Preload the hero image | / | 3 | 1 | 3.0 | the plugin can apply |

## Not run

| Check | Why |
|---|---|

## Fixes and re-measure

| # | Fix | Page | Before | After | Evidence | Kept |
|---|---|---|---|---|---|---|
```
