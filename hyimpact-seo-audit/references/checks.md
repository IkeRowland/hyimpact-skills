# SEO audit checks

Use this list for every step of the whole-site audit. Each row says what to look at, which ability gives it, and the default severity. Raise or lower a severity only with a reason you write in the finding.

Severities: **Critical** (stops pages being found or indexed, or hurts the whole site), **High** (hurts important pages or many pages), **Medium** (a real gap on some pages), **Low** (polish).

Evidence labels: `settings` (the site's own settings), `content` (what the page holds), `lab` (a PageSpeed lab run), `field` (real-user Chrome data), `search-console`, `inference` (your judgment from the other evidence; say what it rests on).

## Setup and site-wide (`seo-check-setup`, `seo-audit-site`)

| Check | Default severity |
|---|---|
| Search engines discouraged in WordPress settings | Critical |
| Site not on HTTPS, or mixed HTTP and HTTPS addresses | Critical |
| No SEO plugin printing titles and descriptions, or two plugins printing them | High |
| Plain permalinks (`?p=123`) | High |
| No XML sitemap, or a sitemap hidden or blocked | High |
| robots.txt blocks important paths | Critical |
| Organization name or logo missing | Medium |
| Default tagline still set | Low |
| Search Console not set up in the plugin | Medium |
| IndexNow off | Low |
| Page HTML over 1 MB (warn) or 2 MB (fail), or head tags past 2 MB | High (fail), Medium (warn) |
| Scripts that both push browser history and listen for the back button | Medium: name the plugin or theme, never suggest removing it without the owner's decision |

Every `fail` from `seo-audit-site` is at least High. A `warn` is Medium unless the table says otherwise. `info` and `pass` are not findings. `na` goes under "Not run" with its reason.

## Crawler access (`seo-check-crawler-access`)

| Check | Default severity |
|---|---|
| Googlebot or Bingbot blocked by robots.txt or by the server | Critical |
| AI search agents (for example ChatGPT's or Perplexity's search crawlers) blocked | Medium |
| No decision recorded on AI training crawlers | Low: it is the owner's choice either way |
| A firewall or CDN answers crawlers differently from browsers | High |

## Page SEO (`seo-list-pages`, `seo-get-head`, `seo-analyze-post`)

| Check | Default severity |
|---|---|
| Important page set to `noindex`, or canonical pointing to another page | Critical |
| Missing title, or the same title on several pages | High |
| Title over about 60 characters or under about 20 | Low |
| Missing meta description, or duplicated | Medium |
| Description over about 160 characters | Low |
| No H1, or more than one H1, on a key page | Medium |
| Thin content on a key page (under about 300 words) | Medium |
| Open Graph title or image missing on key pages | Low |

**Headings:** `seo-analyze-post` doesn't count H1s. Read the content with `hyimpact/gutenberg-get-content` (pass `include_raw_content: true`, `include_attributes: false`, `max_depth: 0`: headings inside Custom HTML blocks only show in the raw content) for block-editor pages, or the builder's read ability (for example `hyimpact/elementor-get-content`) for builder pages, and count H1 to H6 in order. Say the count is for the page content: the theme may print the page title as another H1. Its answer also says how to open the Block Editor Queue; that is for changes, so ignore it in an audit.

Count pages per issue. A finding that affects many pages is one finding with a page count and up to ten example URLs.

## Schema (`seo-get-head` schema and schema errors)

| Check | Default severity |
|---|---|
| `schema_errors` not empty on any page | High |
| No Organization or WebSite schema on the home page | Medium |
| Pages that should carry a type (Article on posts, Product on products, LocalBusiness on a local business's home or contact page) without it | Medium |

## Redirects and 404s (`seo-redirects-list`, `seo-404-log`)

| Check | Default severity |
|---|---|
| Redirect chains or loops | High |
| 404s with many hits from real visitors (a referer on the site or another site) | High |
| 404s that look like bot probes (`wp-login`, `.env`, `xmlrpc`) | Not a finding: mention they can be ignored |
| Inactive redirect rules for paths that now 404 | Medium |

## Internal links (`seo-links`)

| Check | Default severity |
|---|---|
| Key page with no internal links pointing to it (orphan) | High |
| Other orphan pages | Medium |
| Links to redirected or missing pages | Medium |

## Images (`list-media`, `seo-check-performance`)

| Check | Default severity |
|---|---|
| Images missing alt text | Medium (High if on key pages): also an accessibility issue |
| Large images not lazy-loaded, or missing width and height | Medium |
| No modern image format (WebP or AVIF) for large images | Low |

## Speed (`google-psi-results`, `google-psi-run`)

Prefer field data (real users) over lab data. Label which you used.

| Check | Default severity |
|---|---|
| Field LCP over 4 s, INP over 500 ms or CLS over 0.25 (poor) | High |
| Field metrics in "needs improvement" | Medium |
| No field data: lab performance score under 50 on mobile | Medium, labeled `lab` |
| Top opportunities with large estimated savings | Medium: name the top two |

Run PageSpeed at most three times per audit, one at a time. On a quota or connection error, mark speed "not run (quota)" or "not run (Google not connected)" and go on.

## Search Console

Read search data only through the plugin's Search Console abilities. The plugin knows where the site's Google data comes from: HyIMPACT's own Google connection, or Google Site Kit (read-only). Never read Site Kit or Google any other way, and never set up or change the Google connection during an audit (the plugin may suggest `google-gsc-setup`: that is a change).

1. Call `hyimpact/google-gsc-status`. Note its `source` (`hyimpact` or `site_kit`).
   - `connection` is `connected` and `property` is set: go on with step 2. Write "Search Console read through <HyIMPACT's Google connection, or Site Kit>" at the top of the section.
   - Otherwise write under "Search Console": "Not connected: the site isn't connected to Google in HyIMPACT, so this audit has no search data. Connect it on HyIMPACT > Google to add it next time." Go on. If the answer has no `source` (plugins before 5.9.2) and the site uses Site Kit, add: "If Search Console is set up in Site Kit, updating HyIMPACT to 5.9.2 or later lets this audit read it."
2. **Totals and top lists.** `hyimpact/google-gsc-query` for the last 28 days: `dimension: total`, then `page` and `query` (top 25 each). Note the `range` and `synced_through` it reports.
3. **Change.** `hyimpact/google-insights` (28 days) for the change against the period before and the Google updates that overlap it.
4. **Indexing.** With `source: hyimpact`: `hyimpact/google-gsc-inspect` for the home page and up to four key or problem pages (pages with findings, or top pages with falling clicks). Indexing verdicts other than indexed are High. With `source: site_kit`: list "URL inspection" under "Not run" with the reason "Search Console is read through Site Kit; URL inspection needs HyIMPACT's own Google connection".
5. **Errors.** If a Search Console call answers an error (for example Site Kit refusing the connected user), mark that check "not run", quote the reason under "Not run", raise a Medium finding that names the screen the message points to, and go on.
6. **Link search data to findings.** Add the page's clicks and impressions to each page finding, and raise a finding one level when it affects a top 10 page by clicks. When clicks are too few to rank pages (under 10 in total), rank by impressions instead and say so.
7. Every number in this section names "Search Console, <start date> to <end date>". If the insights answer also has Analytics data, you may add sessions and key events with "Google Analytics, <start> to <end>"; never mix the two sources in one number.
