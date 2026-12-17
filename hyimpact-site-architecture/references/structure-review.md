# Structure review

## What to check

| Area | Check | Finding when |
|---|---|---|
| Depth | Clicks from the home page through menus and links, estimated from the menus and `seo-links` | A key page (site brief, top Search Console page, product or service) is more than three clicks deep |
| Orphans | `seo-links` orphans | A published, indexable page has no internal link to it (menus don't count as context links but do give a path) |
| Sections | URL tree from `seo-list-pages` | Pages that belong together sit at the root with no parent, or one section mixes unrelated topics |
| URLs | Each URL | Upper case, underscores, dates in page URLs, stop-word strings, IDs (`?p=`, `page-2`), more than five words, a trailing `-2` from a duplicate title, or the same topic at two URLs |
| Permalinks | `seo-check-setup` | Plain permalinks (`?p=123`): High, everything else depends on it |
| Duplicates | Titles and slugs | Two pages with the same or near-same title or intent |
| Menus | `menus-list`, `menu-get` | Menu links to redirected, draft or missing pages; more than about 7 top-level items; key pages missing; a menu item whose label doesn't match its page |
| Internal links | `seo-links` with `post_id` for key pages | A key page gets fewer than three links from other pages; links with non-descriptive anchors ("click here", "read more") |
| Redirects | `seo-redirects-list` | Chains (A to B to C), redirects to pages that are redirected, gone or not indexable, redirects with no hits in a year that cover nothing important (keep them unless the user wants them cleaned) |
| 404s | `seo-404-log` by hits | 404s with real hits that have an obvious target |
| Thin sections | Page list | Category or tag archives with one post; empty WooCommerce categories |

Rate each finding Critical, High, Medium or Low: Critical blocks people or search engines from whole sections; High hides key pages or wastes their links; Medium makes the site harder to use; Low is tidiness.

## Performance budget

A budget is the most each kind of page may weigh or take, so later changes don't make the site slower. Set one row per template (home, standard page, post, product, archive) from the measured baseline:

| Metric | Budget | Source of the baseline |
|---|---|---|
| Largest Contentful Paint (LCP) | 2.5 s or less on mobile | Field data when PageSpeed has it, otherwise the lab run |
| Interaction to Next Paint (INP) | 200 ms or less | Field data only; "no field data" otherwise |
| Cumulative Layout Shift (CLS) | 0.1 or less | Field, else lab |
| Total page weight | 1.5 MB or less on mobile (tighter if the baseline is already lower) | Lab run's total byte weight |
| JavaScript | 400 KB or less, compressed | Lab run |
| Images on first screen | The largest image 200 KB or less | Lab run |
| Requests | 60 or fewer | Lab run |

When the baseline already beats a budget, set the budget at the baseline plus 10% so it can't drift. When it misses, keep the target and list the gap as a finding for `hyimpact-performance`. Name every number's source and date; when PageSpeed can't reach the site (for example a local address), write "not measured" and give the targets only.

## Menus and internal links (when agreed)

- **Menus:** read with `hyimpact/menu-get`, change with `hyimpact/menu-save` (target type `menu`, the menu's id), the whole menu as it should be. Read it back and compare. Keep every item the user didn't ask to change.
- **Internal links:** a link added to a page is an edit to that page's content: through its builder's built-in skill, or queued for the block editor as the shared steps say. Plan the exact sentence and anchor on each page.

## Review layout

```markdown
# Structure review: <site name>

Date: <YYYY-MM-DD> · Pages: <n> pages, <n> posts, <n> products · Evidence: plugin page list, link scan, menus,
redirects, 404 log, PageSpeed (<dates>)

## Summary
Three sentences: how the site is organised, the biggest problem, what to do first.

## Site map
The URL tree, indented by section, with depth and status (live, draft, redirected, orphan).

## Findings
| # | Severity | Area | Finding | Evidence | Recommendation |
|---|---|---|---|---|---|

## Recommendations
Ranked by effect and effort: structure, URLs, menus, internal links, redirects.

## Performance budget
The budget table per template with the baseline.

## Redirect map
Every URL the recommendations change or remove (or "see REDIRECT-MAP-<date>.md").

## Not run
Checks that didn't run, with the reason.
```
