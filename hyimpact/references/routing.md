# Routing table

Pick the row whose job fits the user's request best. Route only to a skill that is installed. "Needs" says what the skill relies on beyond a connected site.

| Job | Example requests | Skill | Wave | Needs |
|---|---|---|---|---|
| Audit SEO for the whole site or one page, and plan the fixes | "Audit my site's SEO" · "Check the SEO of /pricing/" · "Why isn't my site ranking?" · "What should I fix first for SEO?" · "Is my new page set up right for Google?" | `hyimpact-seo-audit` | 1 | Search Console data only when the site is connected to Google; works without it |

## Handled here, not routed

| Job | Example requests |
|---|---|
| Learn or update the site brief and voice | "Set up my site brief" · "Our audience changed" · "Update our brand voice" |
| Say what to do next | "What should I work on?" · "Where do I start?": suggest the SEO audit if no recent audit exists in `hyimpact/<domain>/audits/`, otherwise its top open action plan items |

## Not covered by the installed skills

Decline these plainly, with what you can do instead. More skills arrive in later releases; if a newer release is available (shared step 3), say so.

- Changing the site: fixing SEO issues, editing pages, menus, forms or settings.
- Writing or publishing content (pages, blog posts, product copy).
- Design, page builds, redesigns, launches, clones or migrations.
- Speed fixes, accessibility fixes, tracking and analytics set-up, local SEO, store work.
- Updates, backups, malware, security reviews and troubleshooting.
- Anything not about the connected WordPress site (ads accounts, social media, email campaigns).
