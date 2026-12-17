# Redirects

## Rules for a good map

- **One hop.** Every old URL goes straight to its final URL. Never to a URL that is itself redirected.
- **Closest match.** The new URL answers what the old one did. Merged pages go to the page they were merged into; removed pages to the nearest parent section; nothing fits → `410` (gone). Never send everything to the home page.
- **301 by default.** Use `302` or `307` only for a change the user says is temporary (a seasonal page). `410` for pages removed for good with no replacement.
- **Exact matches** for single pages. A `prefix` rule for a whole moved section (`/blog/` to `/news/`) only when every page below it keeps its slug; check a few with `test_url` before and after.
- **Paths, not full URLs,** for targets on this site (`/contact/`). Full URLs only for another domain.
- **Never** redirect the home page, a URL that is the target of another redirect, or a live page someone still links to, unless that page is being removed or renamed in this plan.
- **Keep old redirects** unless the user asks to clean them up: they still catch old links.

## Map layout

```markdown
# Redirect map: <site name>

Date: <YYYY-MM-DD> · Source: structure review | user's list | 404 log

| # | Old URL | New URL | Code | Match | Reason | Check before | Saved | One hop |
|---|---|---|---|---|---|---|---|---|
| 1 | /old-page/ | /new-page/ | 301 | exact | renamed | new URL live, indexable | | |
```

"Check before" says what you confirmed: the old URL is on the site, the new URL is live and indexable, no conflict. "Saved" and "One hop" are filled in after applying.

## Dry run

Send the whole map to `hyimpact/seo-redirect-save` with `redirects` and `dry_run: true`. It refuses invalid fields, a rule that matches every URL, a target the rule itself matches, and a two-hop loop, and says what it would create or update. Fix every refused row before you plan the change.

## Finding chains in existing redirects

For each active redirect from `hyimpact/seo-redirects-list`:

1. Call `hyimpact/seo-redirects-list` with `test_url` set to its target (a path on this site).
2. If another redirect answers the target, it is a chain: the fix is to save the first redirect with its `id` and the final target.
3. If the target is on this site, check it with `hyimpact/seo-get-head` and its `url`: a missing page, a 404 or a noindex page is a dead target.

## One-hop check after applying

For every redirect saved or changed in the run, and every redirect the watcher added for a URL change:

1. `hyimpact/seo-redirects-list` with `test_url` set to the old URL: the answer must be this redirect, with the planned target and code.
2. `hyimpact/seo-redirects-list` with `test_url` set to the target: no redirect may answer. If one does, it's a chain: fix it and check again.
3. `hyimpact/seo-get-head` with the target's `url` (or its `post_id` when you know it, always for WooCommerce products): the page exists, is published and is indexable. If the answer is the home page for a target that isn't the home page, the URL wasn't resolved: read it by `post_id` instead. A deliberate `410` has no target to check.
4. Write the result in the map's "One hop" column: `yes`, `fixed (was a chain via <URL>)` or `no: <why>`. Any `no` is reported to the user and recorded in the run record.

These checks read the plugin's own redirect engine, which answers as the live site would for redirects the plugin serves. Redirects set elsewhere (the server, the host or a CDN) aren't visible to it: say so when the setup shows another redirect handler.
