# Single-page audit

Use this for one URL on the connected site. It takes a minute or two; skip the long-run steps.

1. **Find the page.** Call `hyimpact/seo-get-head` with the URL's path. Note `kind`, title, description, robots, canonical, social tags, schema and `schema_errors`. If `kind` is `not_found`, say the page returns "not found" and check `hyimpact/seo-redirects-list` with `test_url` for a redirect that should answer it.
2. **Head.** Rate title, description, robots and canonical with the "Page SEO" rows in [checks.md](checks.md).
3. **Content and headings.** If the page is a post or page, call `hyimpact/seo-analyze-post` with its id (from `hyimpact/seo-get-page-seo` with the slug, or `hyimpact/seo-list-pages`). Note words and the checks it reports. Count H1 to H6 from the content read ("Headings" in [checks.md](checks.md)).
4. **Schema.** Report `schema_errors` and any missing type the page should carry (see "Schema" in [checks.md](checks.md)).
5. **Page size and scripts.** Call `hyimpact/seo-audit-site` with `parts: ["pages"]` and `urls` set to this URL.
6. **Links.** Call `hyimpact/seo-links` with the post id: links out, links in. No links in means an orphan page.
7. **Images.** Use the image checks from step 3's analysis; if it lists none, call `hyimpact/list-media` for images attached to the page. List images missing alt text.
8. **Speed.** `hyimpact/google-psi-results` for the URL; if there's no result from the last 24 hours, one `hyimpact/google-psi-run` (mobile). Field data first, labeled.
9. **Search Console** (when `hyimpact/google-gsc-status` says connected, see [checks.md](checks.md)): `hyimpact/google-gsc-query` with `live: true`, `dimensions: [query]` and one filter `page equals <URL>` (last 28 days) for the page's queries; `hyimpact/google-gsc-inspect` for its indexing verdict only when `source` is `hyimpact`, otherwise list it under "Not run" with the reason.

## Layout (`PAGE-<slug>-<YYYY-MM-DD>.md`)

```markdown
# Page SEO check: <URL>

- **Date:** <YYYY-MM-DD> · **Site:** <site URL> · **Search data:** <Search Console, <start> to <end>> or <not connected>
- **Changes made:** none (read-only)

## Summary
<Two or three sentences.>

## Findings and fixes

| # | Severity | Finding | Evidence | Fix |
|---|---|---|---|---|

## Not run

## Search Console
```
