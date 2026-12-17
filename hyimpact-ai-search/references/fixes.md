# AI search fixes

Use only abilities discovery listed. Read the current value first; it is the undo.

| Fix | Ability | Target type (for the proposal) | Undo |
|---|---|---|---|
| Allow an AI search or user-triggered agent in robots rules (HyIMPACT SEO module live) | `hyimpact/seo-set-settings` with `settings.ai_crawlers` (`allow`, `block`, `enabled`) | `setting`, no id | Save the previous `ai_crawlers` values |
| Record the owner's training decision (only their words) | `hyimpact/seo-set-settings` with `settings.ai_crawlers.training` (`allow`, `block` or empty) | `setting`, no id | Save the previous value |
| Robots rules when the module isn't live | `hyimpact/seo-write-site-file` with `filename: robots.txt`, `mode: append` | `setting`, no id | Write back the previous file |
| Serve a generated llms.txt (module live) | `hyimpact/seo-set-settings` with `settings.llms_txt.enabled: true` (and `header`) | `setting`, no id | `enabled` back to its previous value |
| Write llms.txt by hand | `hyimpact/seo-write-site-file` with `filename: llms.txt` | `setting`, no id | Write back the previous content, or empty |
| Organization identity: name, logo, profiles (module live) | `hyimpact/seo-set-settings` with `settings.organization` (`type`, `name`, `logo`, `same_as`) | `setting`, no id | Save the previous `organization` |
| Schema on one page | `hyimpact/seo-set-schema` with `post_id` and an object with `@type` (or a `@graph`) | `post`, the page's id | Read the page's schema with `hyimpact/seo-get-head` first; set it back |
| Page title and description that state the answer | `hyimpact/seo-set-page-seo` with `post_id` | `post`, the page's id | Set back the values read first |
| Tell search engines a changed page is updated | `hyimpact/seo-indexnow-submit` (only for URLs changed outside the editor) | `setting`, no id | Nothing to undo |

Notes:

- `hyimpact/seo-set-schema` ignores an object without `@type`, even with an `@id`. Always send `@type`.
- Robots rules: never remove a rule the owner wrote; add to it. Never block an AI search agent unless the owner asks.
- After each fix, re-check: `hyimpact/seo-check-crawler-access` for robots rules and llms.txt, `hyimpact/seo-get-head` for schema and page SEO.

## For a person

- A firewall, CDN or host block on AI agents: the host's or firewall's bot settings.
- Content rewrites the user didn't approve, new pages, author pages and sources: the content team, or `hyimpact-seo-audit`'s plan for the page.
- Profiles listed in `sameAs` that don't exist yet.
