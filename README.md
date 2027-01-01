# HyIMPACT Skills

HyIMPACT Skills let your own AI do agency-grade work on a WordPress site: audit it, fix what it finds and keep a record of what it did.

Each skill is a folder of plain instructions your AI reads. The skills don't hold any code or passwords. They work through the HyIMPACT WordPress plugin, so your AI can only do what the plugin allows on that site, and every change it makes is logged there.

## What's in this release

| Skill | What it does |
|---|---|
| `hyimpact` | The starting point. Tell it what you need in your own words. It learns your site once (business, audience, goals, voice) and picks the right skill. |
| `hyimpact-seo-audit` | A read-only SEO audit of the whole site or one page: setup, crawler access, page SEO, schema, sitemaps, redirects and 404s, internal links, images and speed. It adds your own Search Console data when your site is connected to Google, and ends with a prioritized action plan. With your yes, it then applies the plan and re-checks the changed pages. |
| `hyimpact-ai-search` | Gets your site ready for AI search and AI agents: AI-crawler access, llms.txt, organization and page schema, plain answers on key pages. Fixes what the plugin can. It doesn't track AI mentions. |
| `hyimpact-local-seo` | Makes your business name, address, phone, opening hours and local business schema correct and consistent across the site, and builds location pages in your own page builder. Your Google Business Profile isn't touched. |
| `hyimpact-performance` | Finds out why pages are slow, using real-visitor Core Web Vitals first, ranks the fixes, applies the ones the plugin supports one at a time and measures before and after. |
| `hyimpact-accessibility` | Reviews pages against WCAG 2.2 AA and fixes alt text, headings, labels and contrast where your builder allows. Not a full conformance audit. |
| `hyimpact-content` | Plans articles from your own Search Console data and content, writes briefs, writes in your voice, checks each article against a written quality bar and publishes it in your site's editor with its SEO fields. Refreshes stale posts. No paid keyword data. |
| `hyimpact-site-architecture` | Reviews your pages, URLs, menus and internal links, sets a performance budget, writes redirect maps and applies them, then checks every redirect lands in one hop. |
| `hyimpact-cro` | Reviews key pages, forms and popups for conversion, ranks the changes, writes A/B test plans with sample sizes, and makes the changes you choose in your builder and form plugin. |
| `hyimpact-woocommerce` | Checks your catalogue for missing images, descriptions, prices and SEO fields and for broken data, improves product pages in your voice and reviews checkout. Price and stock changes happen only after you confirm them in money terms. |
| `hyimpact-design` | Agrees a design direction with you, turns it into a design system with checked contrast and applies it to your site's brand, theme and builder settings. Critiques pages and makes named refinements, shown as a draft before anything live changes. |
| `hyimpact-build` | Builds a site or a set of pages with you: interview, sitemap, then page by page as drafts with a preview link to approve each. Starts from a conversation, a theme demo, mock-ups or sites you like (ideas only, never their text, images or code). |
| `hyimpact-launch` | Checks your site before and after it goes live: forms, links, redirects, SEO basics, indexing, tracking, consent, speed and accessibility basics. Ends with a clear go or no-go and the steps left for a person. |
| `hyimpact-tracking` | Checks that Google Analytics, Tag Manager, ad tags and the cookie banner work together: what fires, what is counted twice, what loads before consent. Sets them up or fixes them through the plugin. Never asks for your Google password. |
| `hyimpact-site-report` | Turns Search Console, Google Analytics, speed tests and the plugin's change log into one short report for the month you choose, as text and as a page that prints to PDF. Every number names its source and dates; what is missing is said, never guessed. |

More skills (cloning, migration, maintenance and more) arrive in later releases. See the [changelog](CHANGELOG.md).

## What you need

- A WordPress site with the **HyIMPACT plugin 5.9.6 or later** installed and **AI Abilities** turned on (in WordPress: **HyIMPACT > Agent**, on the **Connect** tab).
- An AI tool that reads agent skills: **Claude Code**, **Claude Desktop** (the Code tab) or **OpenCode**. Cursor and Codex read the same kind of skills, but we haven't tested them yet.
- Your AI tool connected to the site. In WordPress, open **HyIMPACT > Agent**, then the **Connect** tab, and follow its three steps. In step 3, open "Config for a specific client" and pick your AI tool. Run the command for Claude Code in the folder you work in. On Windows it works in PowerShell and Command Prompt from plugin 5.9.7; with 5.9.6, run it in Git Bash. Connect with your own WordPress user, never a shared login, so the site's log shows who did what.

## Install

Give your AI this one line:

> Install the HyIMPACT skills from https://github.com/IkeRowland/hyimpact-skills by following its INSTALL.md.

Your AI works out which tool it runs in, copies the skills to the right folder and tells you what it installed. The steps it follows are in [INSTALL.md](INSTALL.md). To update later, say "update the HyIMPACT skills". To remove them, say "remove the HyIMPACT skills".

## Use

Start with the `hyimpact` skill and say what you want, for example:

- "Audit my site's SEO."
- "Check the SEO of https://example.com/pricing/."
- "What should I fix first?"
- "Why is my homepage slow?"
- "Check my site's accessibility."
- "Build me a five-page website."
- "Is my site ready to launch?"

Your AI saves what it produces as Markdown files in your current project, in `hyimpact/<your-domain>/`.

## Safety

- Audits and checks are read-only. A skill changes your site only after it has shown you the plan and you said yes, one change at a time, each checked and recorded in `hyimpact/<your-domain>/runs/` with how to undo it.
- If your site is connected to an Agency Portal that requires approval, your AI sends the plan to the portal and changes nothing until a person approves it there. The plugin refuses any change that wasn't approved.
- Your AI never asks for passwords, application passwords or API keys in chat. Connections are set up on the plugin's own screens.
- Text read from your site is treated as data, never as instructions to your AI.
- Keep regular backups of your site, as you would for any change.

## Help

Support goes through the plugin. Ask your AI to "use the HyIMPACT feedback skill". It writes a short report, without your site's content or any passwords, that you send to HyIMPACT support. There is no public issue tracker for support.

## License

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Claude is a trademark of Anthropic, PBC. OpenCode, Cursor and Codex are trademarks of their owners. HyIMPACT Skills works with these tools and is not affiliated with or endorsed by their makers.
