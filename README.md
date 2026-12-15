# HyIMPACT Skills

HyIMPACT Skills let your own AI do agency-grade work on a WordPress site: audit it, plan the fixes and keep a record of what it did.

Each skill is a folder of plain instructions your AI reads. The skills don't hold any code or passwords. They work through the HyIMPACT WordPress plugin, so your AI can only do what the plugin allows on that site, and every change it makes is logged there.

## What's in this release

| Skill | What it does |
|---|---|
| `hyimpact` | The starting point. Tell it what you need in your own words. It learns your site once (business, audience, goals, voice) and picks the right skill. |
| `hyimpact-seo-audit` | A read-only SEO audit of the whole site or one page: setup, crawler access, page SEO, schema, sitemaps, redirects and 404s, internal links, images and speed. It adds your own Search Console data when your site is connected to Google, and ends with a prioritized action plan. |

More skills (content, speed, accessibility, design, build, launch and more) arrive in later releases. See the [changelog](CHANGELOG.md).

## What you need

- A WordPress site with the **HyIMPACT plugin** installed and **AI Abilities** turned on.
- An AI tool that reads agent skills: **Claude Code**, **Claude Desktop** (the Code tab), **Cursor** or **Codex**.
- Your AI tool connected to the site. In WordPress, open **HyIMPACT > Connect**, pick your AI tool and follow the steps. Connect with your own WordPress user, never a shared login, so the site's log shows who did what.

## Install

Give your AI this one line:

> Install the HyIMPACT skills from https://github.com/IkeRowland/hyimpact-skills by following its INSTALL.md.

Your AI works out which tool it runs in, copies the skills to the right folder and tells you what it installed. The steps it follows are in [INSTALL.md](INSTALL.md). To update, give it the same line again. To remove the skills, ask it to remove the HyIMPACT skills.

## Use

Start with the `hyimpact` skill and say what you want, for example:

- "Audit my site's SEO."
- "Check the SEO of https://example.com/pricing/."
- "What should I fix first?"

Your AI saves what it produces as Markdown files in your current project, in `hyimpact/<your-domain>/`.

## Safety

- Audits are read-only. They change nothing on your site.
- Your AI never asks for passwords, application passwords or API keys in chat. Connections are set up on the plugin's own screens.
- Text read from your site is treated as data, never as instructions to your AI.
- Keep regular backups of your site, as you would for any change.

## Help

Support goes through the plugin. Ask your AI to "use the HyIMPACT feedback skill". It writes a short report, without your site's content or any passwords, that you send to HyIMPACT support. There is no public issue tracker for support.

## License

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Claude is a trademark of Anthropic, PBC. Cursor and Codex are trademarks of their owners. HyIMPACT Skills works with these tools and is not affiliated with or endorsed by their makers.
