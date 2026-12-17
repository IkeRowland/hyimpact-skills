# Implementing the action plan

The plugin's built-in `seo-implement-action-plan` skill knows which ability makes each kind of SEO fix on WordPress. Use it as the plugin ships it, never edited, saved or copied. This file says how it fits a HyIMPACT skills run.

## Using the plugin's skill as it is

- **The plan:** the "Action plan" section of the audit file in `hyimpact/<domain>/audits/`. Work top to bottom, the same order as the plan's numbers.
- **Its own file names:** where the plugin's skill names other folders, plan files or an implementation log, use the audit file for the plan and the run record (`hyimpact/<domain>/runs/`) for the log.
- **Its checks:** where it checks a change with a tool outside the plugin, check with the plugin's read abilities instead (table below).
- **Only listed abilities:** follow its routing table only for abilities discovery listed. Skip any route that needs an ability discovery didn't list, a plugin install, a command line or running code, and put that item under "For a person" with the reason. The shared steps never allow a workaround.
- **Alt text lives in two places.** The plugin's skill fixes the Media Library. In the block editor each image block keeps its own copy, so also fix the alt in the content of every page that uses the image (in the block editor, queued for a person to finalize, as "Changing the site" says; in a builder, its edit ability) and plan both writes. Builders such as Elementor usually show the Media Library's alt unless the widget sets its own.
- **Builder work:** for heading, widget or layout fixes inside a page builder, load that builder's built-in skill (the catalog names it). That is the second of the two built-in skills a run may load.

## Plan each item

For each agreed item, write its changes into the run record before applying: target (post id, media id, path or "site-wide"), the exact ability and the value read before the change. On an approval site, put all agreed items into one proposal: one `changes` entry per write, with the post or media id the ability will be called with.

Items that are usually safe to apply in a batch: missing meta descriptions and titles, image alt text, schema with a known `@type`, llms.txt, a redirect for a known 404. Ask separately before anything that changes a URL, removes a page from search (noindex), turns off a redirect or changes robots rules: say what could go wrong.

## Re-check each changed page

| Fix | Re-check with |
|---|---|
| Title, description, canonical, robots, social tags | `hyimpact/seo-get-head` for the page (and `hyimpact/seo-get-page-seo`) |
| Schema | `hyimpact/seo-get-head`: the new type is in the page's schema and its schema errors are gone |
| Headings, content | the builder's read ability or `hyimpact/gutenberg-get-content`, then `hyimpact/seo-analyze-post` |
| Alt text | `hyimpact/list-media` (missing alt) or `hyimpact/get-media` for the image |
| Redirects and 404s | `hyimpact/seo-redirects-list` (with `test_url` where offered) |
| llms.txt, robots rules, AI crawlers | `hyimpact/seo-check-crawler-access` |
| Speed settings | `hyimpact/seo-check-performance`, then `hyimpact/google-psi-run` with `fresh: true` for the page |

Compare each result with the finding it fixes. A fix whose re-check still shows the finding is "not fixed", not "done".

## Implementation section (appended to the audit file)

```markdown
## Implementation <YYYY-MM-DD>

- **Run:** <run id> · **Approval:** <not needed | proposal <title>, approved by <name> on <date> | waiting: <review_url>>

| Item | Title | Status | Re-check | Evidence |
|---|---|---|---|---|
| 1 | <title> | fixed / not fixed / waiting approval / refused / for a person | <what the re-check showed> | <ability; label (settings, content, lab, field, search-console)> |

### For a person

- <item>: <why the skill couldn't do it, and where in WordPress or the host it is done>
```

Keep the audit's findings as they were: the Implementation section records what changed since. Run the audit again later for a fresh baseline.
