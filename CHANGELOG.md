# Changelog

All notable changes to HyIMPACT Skills are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## 1.0.2 (2027-01-01)

### Changed

- The README and the install guide say that, on Windows, the command for connecting Claude Code works in PowerShell and Command Prompt from HyIMPACT plugin 5.9.7. Git Bash is only needed with 5.9.6.
- Only the guides changed; the skills work as in 1.0.1.

## 1.0.1 (2027-01-01)

### Fixed

- The directions for connecting a site and turning modules on now match the HyIMPACT plugin's menu: connect under HyIMPACT > Agent, on the Connect tab, and turn modules on under HyIMPACT > Settings, on the Modules tab. Earlier directions named screens that don't exist.
- Messages that ask you to check AI Abilities, the Google module or the PageSpeed Insights key now say where to find them.
- The install guide prepares all skills first and then moves them in at once, so OpenCode no longer stops partway.

## 1.0.0 (2027-01-01)

The first public release: 15 skills for working on a WordPress site through the HyIMPACT plugin 5.9.6 or later. Tested in Claude Code, the Code tab in Claude Desktop and OpenCode.

### Added

- `hyimpact`: the starting point. Learns your site once with a short site brief, saves it where every skill and AI tool can read it, and routes your request to the right skill.
- `hyimpact-seo-audit`: a read-only SEO audit of the whole site or one page, with your own Search Console data when connected and a prioritized action plan. With your yes, it applies the plan through the plugin and re-checks the changed pages.
- Install guide written for your AI ([INSTALL.md](INSTALL.md)).
- Updates: a skill tells you once when a newer release is out, and "update the HyIMPACT skills" installs it. Every skill checks that your plugin is new enough before it starts (HyIMPACT 5.9.6 or later).
- Changing a site safely: every skill that changes a site plays its plan back first, keeps a run record you can check and resume, verifies each change and can undo it. On a site connected to an Agency Portal that requires approval, the skill sends one proposal for the portal and makes only the approved changes while the approval window is open.
- `hyimpact-ai-search`: AI-crawler access, llms.txt, organization and page schema, plain answers and agent readiness, with fixes through the plugin. No AI-visibility tracking.
- `hyimpact-local-seo`: name, address and phone consistency, local business schema and location pages on the site. Google Business Profile and map rankings are out of scope.
- `hyimpact-performance`: Core Web Vitals from real-visitor data first, causes and ranked fixes; applies the plugin's speed fixes one at a time and measures before and after.
- `hyimpact-accessibility`: a WCAG 2.2 AA review of chosen pages with fixes for alt text, headings, labels and contrast. Not a full conformance audit.
- `hyimpact-content`: content plans from your own Search Console data and content, briefs, articles in your voice checked against a written quality bar, publishing with SEO fields, and stale-post refreshes. No paid keyword data.
- `hyimpact-site-architecture`: a structure review with a performance budget, redirect maps applied through the plugin, and a one-hop check for every redirect.
- `hyimpact-cro`: conversion reviews of pages, forms and popups, A/B test plans with sample size and duration, and changes through your builder and form plugin.
- `hyimpact-woocommerce`: store health, product page improvements and a cart and checkout review. Price and stock changes only after you confirm the exact change in money terms.
- `hyimpact-design`: a design direction agreed in words, a design system with contrast checked, applied through the site's brand, theme and builder settings; scored critiques and named refinements shown as a draft first.
- `hyimpact-build`: new sites and pages from a conversation, a theme demo, mock-ups or sites you like, built page by page as drafts with a preview link for each. From other people's sites it takes patterns only, never text, images or code.
- `hyimpact-launch`: checks before and after going live, with every form tested, a clear go or no-go and the steps left for a person.
- `hyimpact-tracking`: a check of Google Analytics, Tag Manager, ad tags and consent, with set-up and fixes through the plugin, the banner always before the tags. Connecting Google stays on the plugin's own screen.
- `hyimpact-site-report`: a report for a chosen period from Search Console, Google Analytics, PageSpeed and the change log, in Markdown and as one printable HTML file. Missing data is labelled, never estimated.
