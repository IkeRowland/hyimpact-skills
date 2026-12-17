# Routing table

Pick the row whose job fits the user's request best. Route only to a skill that is installed. "Needs" says what the skill relies on beyond a connected site.

| Job | Example requests | Skill | Wave | Needs |
|---|---|---|---|---|
| Audit SEO for the whole site or one page, plan the fixes and apply them | "Audit my site's SEO" · "Check the SEO of /pricing/" · "Why isn't my site ranking?" · "What should I fix first for SEO?" · "Fix the SEO issues from the audit" | `hyimpact-seo-audit` | 1 | Search Console data only when the site is connected to Google; works without it. Fixes need approval on portal sites |
| Get the site ready for AI search and AI agents | "Get us into ChatGPT answers" · "Optimize for AI search" · "Add llms.txt" · "Are AI crawlers blocked?" · "Is my site ready for AI agents?" | `hyimpact-ai-search` | 1 | Fixes need approval on portal sites; no AI-visibility tracking |
| Local business details on the site: name, address, phone, local schema, location pages | "Fix my local SEO" · "Add local business schema" · "Our address is wrong on some pages" · "Make a page for each location" · "Help us show up in local search" | `hyimpact-local-seo` | 1 | Fixes need approval on portal sites; Google Business Profile and map rankings are out of scope |
| Diagnose slow pages and fix Core Web Vitals | "Why is my site slow?" · "Fix my Core Web Vitals" · "Improve my PageSpeed score" · "Speed up the homepage" · "Check LCP, INP and CLS" | `hyimpact-performance` | 1 | The plugin's PageSpeed abilities; most automatic fixes need LiteSpeed Cache or Elementor; fixes need approval on portal sites |
| Review and fix accessibility (WCAG 2.2 AA) | "Check my site's accessibility" · "Is my site WCAG compliant?" · "Fix accessibility issues" · "Add missing alt text" · "Make the site usable for everyone" | `hyimpact-accessibility` | 1 | Fixes need approval on portal sites; not a full conformance audit |

## Handled here, not routed

| Job | Example requests |
|---|---|
| Learn or update the site brief and voice | "Set up my site brief" · "Our audience changed" · "Update our brand voice" |
| Say what to do next | "What should I work on?" · "Where do I start?": suggest the SEO audit if no recent audit exists in `hyimpact/<domain>/audits/`, otherwise its top open action plan items |

## Not covered by the installed skills

Decline these plainly, with what you can do instead. More skills arrive in later releases; if a newer release is available (shared step 3), say so.

- Changing the site beyond the jobs above: editing pages, menus, forms or settings for other reasons.
- Writing or publishing content (pages, blog posts, product copy).
- Design, page builds, redesigns, launches, clones or migrations.
- Tracking and analytics set-up, conversion work, store work.
- Google Business Profile, map rankings, reviews, and tracking AI mentions.
- Updates, backups, malware, security reviews and troubleshooting.
- Anything not about the connected WordPress site (ads accounts, social media, email campaigns).
