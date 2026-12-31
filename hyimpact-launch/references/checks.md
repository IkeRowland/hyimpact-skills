# Launch checks

Results: `pass`, `fail`, `not run` (say why), `person`. **Blocks** marks an item that must pass before the site goes live.

## Before launch

| # | Check | How | Passes when | Blocks |
|---|---|---|---|---|
| 1 | Backup | Ask the user; the plugin can't see backups | A backup from today exists off the site and someone can restore it | Yes |
| 2 | Pages are finished | `hyimpact/seo-list-pages`, the build plan, and each page's content with its builder's read ability | No placeholder text, lorem ipsum, square-bracket notes, demo or sample pages among what goes live | Yes |
| 3 | Legal pages | Page list, footer menu | A privacy policy with real text is published and linked; a cookie policy when the site sets cookies. The wording is for the client or their adviser | Yes |
| 4 | Forms | "Testing forms" below | Every form accepts an entry and its notification is handed to the mail server | Yes |
| 5 | Links | "Broken links" below | No link in the menus or on key pages leads to a missing or draft page | Yes for menus and key pages |
| 6 | Menus | `hyimpact/menus-list`, `hyimpact/menu-get` | The main and footer places have a menu; every item leads to a published page | Yes |
| 7 | Redirects | `hyimpact/seo-redirects-list`, with `test_url` for each old address | Each old address answers with one 301 to a live page; no chains | Yes when replacing a site |
| 8 | Page titles and descriptions | `hyimpact/seo-list-pages`, then `hyimpact/seo-get-head` for key pages | Unique title and description; canonical on the address the site will have; one H1 | No |
| 9 | Indexing settings | "Indexing" below | The plan is clear: hidden now, open at launch, and who switches it | Yes |
| 10 | Sitemap and crawlers | `hyimpact/seo-check-crawler-access`, `hyimpact/seo-check-setup` | Search crawlers aren't blocked by robots.txt or the server; no old file hides the plugin's own | No |
| 11 | Tracking | `hyimpact/google-get-tags`, `hyimpact/google-check-tags` | The IDs the user expects are set and found in the page, once each | No |
| 12 | Consent | `hyimpact/consent-get-inventory`, `hyimpact/modules-list` | A banner is live when the site sets tracking cookies; nothing unlisted loads before consent | Yes when tracking is on |
| 13 | Speed | `hyimpact/google-psi-results`, or `hyimpact/google-psi-run` on mobile for home and one key page | Lab LCP 2.5 s or less and layout shift 0.1 or less; slower is a `fail` with the number. Not reachable from the internet: `not run` | No |
| 14 | Accessibility basics | Page content of key pages: alt text, heading order, link text, field labels; PageSpeed's accessibility score when item 13 ran | No missing alt text, label or H1 on key pages. This isn't a full review: say so | No |
| 15 | Phones | Your own browser at 390px wide, or ask the user to open the home page and a form on a phone | Nothing cut off; the menu opens; the form can be sent | Yes |
| 16 | Name, logo, icon | `hyimpact/site-get-brand` | Site name and tagline are real, not "Just another WordPress site"; logo and site icon set | No |

Key pages: the home page, the pages named in the site brief, and every page with a form.

### Testing forms

1. Find every form: the form plugin's list ability (prefix `cf7-`, `gravityforms-`, `wpforms-`, `fluentforms-`, `formidable-`, `ninja-`). Read each one's notification settings: who gets the email.
2. Ask question 3, with the recipients.
3. For each form, `hyimpact/form-test-submit` with `plugin` and `form_id`. At most 10 an hour per site; with more forms, say so and finish later.
4. Read the answer:
   - `submitted` false or `errors`: `fail`, with the field and message. If a test value was the problem, correct it with `values` and try once more.
   - A notification with `sent` false: `fail`, with its `error`. The form works but no one will hear about it.
   - `sent` true: the mail server took it. Ask the recipient to confirm it arrived (and isn't in spam) before you call it a `pass`; until then write "sent, arrival not confirmed".
   - `sent` null: a mail plugin took it without saying. Ask the recipient.
5. `hyimpact/form-test-cleanup` with the `entry_id` when there is one. When there is none, say the plugin kept no entry.
6. A form no page shows is listed, not failed.

On an approval site declare, per form, `hyimpact/form-test-submit` and `hyimpact/form-test-cleanup` with `target_type` `form` and, for the submit, the form's id. The cleanup takes the entry's id, which isn't known in advance: leave its `target_id` out, and if the site refuses the cleanup, stop and give a person the entry to delete.

### Broken links

- `hyimpact/seo-links` for the site's summary and, with `post_id`, for each key page. It reads block-editor content only: for pages made with a page builder, take the links from the builder's content.
- For each internal address without a known page, `hyimpact/seo-get-head` with `url`: `kind` `not_found` is a broken link. A link to a draft is broken for visitors.
- `hyimpact/seo-404-log`, most hits first, shows what visitors already ran into.
- Links to other sites aren't checked by the plugin: open the important ones in your own browser, or list them for the user.
- Links that still point to the staging address are a `fail`.

### Indexing

- `hyimpact/seo-get-head` for `/` and one inner page: read `robots`.
- **Before launch**, `noindex` on a staging copy is right: `pass`, plus a `person` step, "untick 'Discourage search engines' in Settings > Reading when the site goes live". If the site is open to search engines while unfinished, tell the user.
- On a site that needs no approval, `hyimpact/site-setup` with `{"dry_run": true, "legal": {"privacy": true}}` changes nothing and returns a `checklist` with the search-engine setting, permalinks, legal pages, placeholder copy and images (it needs one section to run). Use it as a second source for items 2, 3, 9 and 16. Its "real copy" line only spots untouched demo pages: still read the pages for placeholders.
- Key pages must not be `noindex` one by one: that stays on after launch.

## After launch

| # | Check | How | Passes when |
|---|---|---|---|
| A1 | Right site | `hyimpact/seo-check-setup` site address | It is the live domain, with https |
| A2 | HTTPS | Your own browser, or ask the user to open the site with `http://`, with and without `www` | All four forms end on one https address with no warning. The plugin can't see the certificate |
| A3 | Indexing | `hyimpact/seo-get-head` for `/` and key pages; `hyimpact/google-gsc-inspect` when Search Console is connected | No `noindex`; the canonical is the live address |
| A4 | Old addresses | `hyimpact/seo-redirects-list` with `test_url` for each; `hyimpact/seo-404-log` | One 301 each, to a live page; no busy 404s |
| A5 | Tracking and consent | `hyimpact/google-check-tags`; ask the user to look at the real-time report after accepting cookies | The tag is found, and a visit shows up |
| A6 | Forms | Test every form again | As before launch, on the live domain |
| A7 | Links to staging | Item 5 again; canonicals and menu links | Nothing points to the old staging address |
| A8 | Sitemap | `hyimpact/google-gsc-status` when connected | The sitemap is known to Search Console; submitting it is the user's choice |
| A9 | Speed | `hyimpact/google-psi-run`, mobile, home and one key page | As before launch; note it as the starting point |

## Steps for a person

Take only those that apply, in this order, and add who does each:

1. Take a fresh backup.
2. Lower the DNS time-to-live a day ahead; point the domain (A or CNAME record) to the new host at launch. **Don't touch the MX, SPF, DKIM and DMARC records**: they carry the email.
3. Turn on the SSL certificate for the domain with and without `www`, and force https in the host's panel.
4. Set the site address in Settings > General if the domain changes; check the home page in Settings > Reading.
5. Untick "Discourage search engines" in Settings > Reading.
6. Clear every cache: plugin, host, CDN.
7. Send mail from the live domain through a proper mail service, and confirm a test email arrives.
8. Renew what expires: domain, plugin and theme licenses.
9. Tell the team who to call if something breaks, and how to go back to the old site.

## LAUNCH-CHECK file

```markdown
# Launch check: <site>
Date · Before or after launch · Skill and version · Plugin version

## Decision: <Ready | Ready once these are done | Not ready>
<two sentences. Blocking items by number>

## Checks
| # | Check | Result | Evidence | Fix or next step | Who |

## Forms
| Form | Page | Accepted | Emails: to, sent, arrived | Entry removed |

## Steps for a person
- [ ] <step, who, when>

## Not run
- <check>: <why, and how to do it>

## Fixed
| Item | What changed | Checked again | Run id |

## After launch
<added on the live domain>
```

Name recipients by role or by the part of the address before "@" when the file may be shared. **Ready** means every blocking item passed. **Ready once these are done** means only `person` steps are left. Anything else is **Not ready**.
