# Routing table

Pick the row whose job fits the user's request best. Route only to a skill that is installed. "Needs" says what the skill relies on beyond a connected site.

| Job | Example requests | Skill | Wave | Needs |
|---|---|---|---|---|
| Audit SEO for the whole site or one page, plan the fixes and apply them | "Audit my site's SEO" · "Check the SEO of /pricing/" · "Why isn't my site ranking?" · "What should I fix first for SEO?" · "Fix the SEO issues from the audit" | `hyimpact-seo-audit` | 1 | Search Console data only when the site is connected to Google; works without it. Fixes need approval on portal sites |
| Get the site ready for AI search and AI agents | "Get us into ChatGPT answers" · "Optimize for AI search" · "Add llms.txt" · "Are AI crawlers blocked?" · "Is my site ready for AI agents?" | `hyimpact-ai-search` | 1 | Fixes need approval on portal sites; no AI-visibility tracking |
| Local business details on the site: name, address, phone, local schema, location pages | "Fix my local SEO" · "Add local business schema" · "Our address is wrong on some pages" · "Make a page for each location" · "Help us show up in local search" | `hyimpact-local-seo` | 1 | Fixes need approval on portal sites; Google Business Profile and map rankings are out of scope |
| Diagnose slow pages and fix Core Web Vitals | "Why is my site slow?" · "Fix my Core Web Vitals" · "Improve my PageSpeed score" · "Speed up the homepage" · "Check LCP, INP and CLS" | `hyimpact-performance` | 1 | The plugin's PageSpeed abilities; most automatic fixes need LiteSpeed Cache or Elementor; fixes need approval on portal sites |
| Review and fix accessibility (WCAG 2.2 AA) | "Check my site's accessibility" · "Is my site WCAG compliant?" · "Fix accessibility issues" · "Add missing alt text" · "Make the site usable for everyone" | `hyimpact-accessibility` | 1 | Fixes need approval on portal sites; not a full conformance audit |
| Plan, brief, write, check and publish articles; refresh old posts | "Plan our blog content" · "Write a content brief for…" · "Write a blog post about…" · "Rewrite this article" · "Refresh our old posts" | `hyimpact-content` | 1 | Search Console data only when the site is connected to Google; works without it. No paid keyword data. Publishing needs approval on portal sites |
| Site structure, URLs, menus, internal links, redirects | "Review my site structure" · "Find orphan pages" · "Plan redirects for the new URLs" · "Fix redirect chains" · "Improve internal linking" | `hyimpact-site-architecture` | 1 | Applying redirects needs the plugin's SEO module live; changes need approval on portal sites |
| Conversion: pages, forms and popups reviewed and improved, A/B test plans | "Get more leads from my site" · "Improve this landing page" · "Review my contact form" · "Make my call to action better" · "Plan an A/B test" | `hyimpact-cro` | 1 | Changes through the page's builder and form plugin; changes need approval on portal sites; the plugin doesn't run A/B tests |
| WooCommerce store: catalogue health, product pages, cart and checkout, price and stock changes | "Check my store" · "Find products with missing images" · "Improve product descriptions" · "Review my checkout" · "Change this product's price" | `hyimpact-woocommerce` | 1 | WooCommerce 9.0 or later; price and stock changes only after you confirm them in money terms; no orders, coupons, shipping or payment changes |
| Design: direction, design system, critique, refinements | "Our site looks generic" · "Pick colors and fonts" · "Make a design system" · "Critique this page's design" · "Make the homepage bolder" · "Fix the spacing" | `hyimpact-design` | 1 | Applying colors and fonts depends on what the theme and builder let the plugin set; changes need approval on portal sites |
| Build a new site or new pages, from a conversation, a theme demo, mock-ups or sites the user likes | "Build me a website" · "Start from a theme demo" · "Build this mock-up in WordPress" · "Make something like this site" · "Add five service pages" | `hyimpact-build` | 1 | Demo imports only on a site that isn't live; patterns only from other people's sites; changes need approval on portal sites |
| Check a site before and after it goes live; test every form | "Is my site ready to launch?" · "Run a pre-launch check" · "We go live tomorrow" · "Check the site after launch" · "Test all my forms" | `hyimpact-launch` | 1 | Form tests send the real notification emails, so it asks first; backups, DNS and SSL are checked by a person |
| Tracking and consent: Google Analytics, Tag Manager, tags, events, cookie banner | "Set up Google Analytics" · "Is my tracking working?" · "Add Google Tag Manager" · "Track form submissions" · "Do we load cookies before consent?" | `hyimpact-tracking` | 1 | Google sign-in happens on the plugin's own screen; without it, paste the tag IDs. Changes need approval on portal sites; no legal advice, no work inside Tag Manager or Google Ads |
| A dated site report: search, visitors, speed and what changed | "Make this month's site report" · "How did the site do last month?" · "What changed on the site?" · "Report for my boss" · "Show me our traffic" | `hyimpact-site-report` | 1 | Read-only. Search and visitor numbers need Google connected in the plugin; without it the report says so. On portal sites the portal holds the official client report |

## Close matches

| The request | Goes to |
|---|---|
| "Improve this page" | Ask what for: looks → `hyimpact-design`; more enquiries or sales → `hyimpact-cro`; search → `hyimpact-seo-audit` |
| One article | `hyimpact-content`; several new pages or a site → `hyimpact-build` |
| A new page for each location | `hyimpact-local-seo` |
| Colors that are hard to read | `hyimpact-accessibility` for one site-wide review; `hyimpact-design` when the colors themselves should change |
| "Test my contact form" | `hyimpact-launch`; "make my contact form better" → `hyimpact-cro` |

## Handled here, not routed

| Job | Example requests |
|---|---|
| Learn or update the site brief and voice | "Set up my site brief" · "Our audience changed" · "Update our brand voice" |
| Say what to do next | "What should I work on?" · "Where do I start?": suggest the SEO audit if no recent audit exists in `hyimpact/<domain>/audits/`, otherwise its top open action plan items |

## Not covered by the installed skills

Decline these plainly, with what you can do instead. More skills arrive in later releases; if a newer release is available (shared step 3), say so.

- Changing the site beyond the jobs above: editing pages, menus, forms or settings for other reasons.
- A full copy of an existing site, or moving a site to another host.
- Store orders, refunds, coupons, payment, tax and shipping settings.
- Google Business Profile, map rankings, reviews, and tracking AI mentions.
- Updates, backups, malware, security reviews and troubleshooting.
- Anything not about the connected WordPress site (ads accounts, social media, email campaigns).
