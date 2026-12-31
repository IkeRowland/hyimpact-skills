# Tracking checks

Results: `pass`, `fail`, `not run` (say why), `person`. Evidence says where it was seen: **setting** (what the plugin is set to do), **page** (in the HTML a visitor gets), **browser** (what really loaded), **data** (what Google received). A setting alone never makes a `pass` for items 5, 6, 9, 12 and 13.

## The list

| # | Check | How | Passes when |
|---|---|---|---|
| 1 | Modules | `hyimpact/modules-list` | Google is `live`. Consent is `live`, or another consent plugin does that job |
| 2 | Who does the job | `hyimpact/modules-conflicts`; `foreign_ids` and `consent_mode_owner` in `hyimpact/google-get-tags` | One plugin prints each tag and one plugin asks for consent |
| 3 | Tags set | `hyimpact/google-get-tags`: `settings`, `plan`, `warnings` | The IDs the user expects are set and planned; each skipped one has a good reason |
| 4 | Tags print here | `tags_print_here`, `environment` | True on the live site. False on a staging copy is right, not a fault |
| 5 | Tags in the page | `hyimpact/google-check-tags` | `found` is true for every ID, and `consent-default` is true when it is listed. `error`, 403 or 503: `not run`, look in a browser |
| 6 | Counted once | "Double counting" below | Each Analytics ID has one sender |
| 7 | Google connection | `hyimpact/google-get-connection` | Needed only for set-up and data. Not connected is a note, not a `fail` |
| 8 | Analytics property | `hyimpact/google-ga4-status` | A property is chosen and its measurement ID is the one in the page |
| 9 | Data arrives | `hyimpact/google-ga4-report`, `days: 7`, then `dimension: event` | Sessions above zero on a site with visitors. Without a connection: `person`, "Analytics > Reports > Realtime, while you visit the site in a private window and accept cookies" |
| 10 | Events | `events` in `hyimpact/google-get-tags` | `enabled` is true, and `providers` holds every form plugin, link type or shop the user cares about |
| 11 | Key events | `key_events` in `hyimpact/google-ga4-status` | The actions the user named are marked as key events. Unreadable: `person` |
| 12 | Banner | `hyimpact/settings-get` with `module: consent`; look at the page | A banner shows to new visitors when the site sets non-essential cookies, with a reject choice as easy as accept, and a link to change the choice later |
| 13 | Before consent | `hyimpact/consent-get-inventory`; "Look as a new visitor" below | Nothing in `unlisted` or `warnings`; no statistics or marketing cookie before a choice |
| 14 | Cookie list | `hyimpact/consent-get-inventory`: `scanned_at`, `browser_at`, `review` | Scanned in the last 90 days, and no cookie without a category |
| 15 | Cookie policy | `hyimpact/consent-get-policy` | A published page is linked from the banner; the policy isn't out of date (`material` is false) |
| 16 | Search Console | `hyimpact/google-gsc-status` | A verified property, and the sitemap known to it. Useful, not required |

Banner and cookie policy on a site with no tags and no non-essential cookies: `pass`, "not needed today", and say it will be needed with the first tag.

**The banner (12) needs eyes on the page.** `banner: true` says it is switched on, not that visitors see it: a cache, an optimizer or a missing script can keep it away, and the footer link shows even then. With no browser, mark it `not run`, don't tell the user that the banner asks first, and have them open the site in a private window and say what they see. With Consent Mode `basic`, a banner that doesn't show also means no Analytics data at all.

A scan stores its result on the site, so it is a change: if `scanned_at` is 0 or old, mark items 13 and 14 `not run` and offer `hyimpact/consent-scan` as the first fix.

The cookie list is from the moment of the last scan (`scanned_at`), not from today. `sources` with only `tags` means the plugin worked the cookie out from its own tag settings at that moment; nobody saw it in a browser. If the list names an ID that is no longer set, it is left over from before the ID was removed: say "the cookie list is out of date" and offer a new scan. Never call it an unknown tag unless the ID is in the page, in `foreign_ids` or was seen in a browser.

`hyimpact/google-check-tags` reads the front page only, as a logged-out visitor, without running scripts. It can't see tags that Tag Manager adds, other pages, or an ID that appears twice. With no ID set it can answer `ok`: that means nothing was missing, not that tracking works.

When `hyimpact/google-get-connection` has `source: site_kit`, `hyimpact/google-ga4-status` and `hyimpact/google-ga4-report` can say "not connected" or "no property" although Site Kit reads the data. Take items 8 and 9 from `hyimpact/google-insights` instead: `analytics` for the last 28 days, and the `google:analytics` line in `health`, which says whether reports and tags match. Item 11 is then `person`.

## Double counting

Look for each of these, and say which one you found:

- The same `G-` ID in `foreign_ids` and in HyIMPACT's settings: the plugin skips its own copy, so it counts once. Tidy up: keep the ID in one place.
- A `G-` ID printed in the page **and** sent from inside Tag Manager. The plugin can't see inside the container: ask, or have the user look under Tags.
- Two different `G-` IDs: fine when both are wanted; ask what the second is for.
- A tag pasted into the theme, a header-and-footer plugin or a page builder's custom code: neither plugin knows about it. A browser shows it; `foreign_ids` may not.
- Site Kit active and sending form events: HyIMPACT sends none (`events.skipped` says so). That is right.

## Look as a new visitor

Only with your own browser, in a fresh private session, never logged in: the plugin leaves out the roles in `exclude_roles`, so a logged-in administrator sees no tags. If you have no browser, mark it `not run` and give these steps to the user.

1. Open the home page. Is there a banner? Before you click anything, list the cookies and the requests to `googletagmanager.com`, `google-analytics.com`, `doubleclick.net` and `facebook.com`.
2. Before a choice, an Analytics request is allowed only as a cookieless ping (Consent Mode set to `advanced`). Any `_ga`, `_gcl` or `_fbp` cookie before a choice is a `fail` where visitors must be asked first.
3. Reject: those cookies stay away. Reload: the banner doesn't come back.
4. In a second fresh session, accept: the Analytics page view goes out **once** per page. Wait about 10 seconds before you count: Analytics sends events in batches, sometimes several in one request.

Don't submit a form or place an order to test an event; use `hyimpact-launch` for form tests.

## Can the numbers be trusted?

- **Yes:** 5, 6 and 9 passed.
- **Not proven:** the tag is in the page, but 6 or 9 couldn't be checked.
- **No:** 5, 6 or 9 failed, or no tag is set.

## TRACKING-CHECK file

```markdown
# Tracking check: <site>
Date · Skill and version · Plugin version · Paired and approval required: <yes or no>

## In short
<Can the numbers be trusted? Does anything load before consent? Two or three sentences.>

## What is installed
| Tag | ID | Printed by | In the page | Data arrives |

## Checks
| # | Check | Result | Evidence and where it was seen | Next step | Who |

## Gaps, most important first
1. <gap>: <what it means for the business> · <fix> · <who>

## Steps for a person
- [ ] <step, where to click>

## Not run
- <check>: <why, and how to do it>

## Changed
| Item | Before | After | Checked with | Run id |
```

Tag IDs are public and may be written down. Never write visitors' data, consent records or a connected Google account's address into the file.
