# AI search checks

Rate each finding **High** (an AI search agent can't reach or read a key page, or the site has no identity in its schema), **Medium** (weaker citability or missing schema on a key page) or **Low** (polish). Label its evidence: `settings`, `crawler request`, `content`, `schema`, `inference`.

## 1. Crawler access

AI agents come in three groups. Treat them differently.

| Group | Examples | Should be |
|---|---|---|
| AI search | OAI-SearchBot, Claude-SearchBot, PerplexityBot, Bingbot, Amazonbot | Allowed. Blocking one removes the site from that assistant's answers. |
| User-triggered (fetch a page a person asked about) | ChatGPT-User, Claude-User, Perplexity-User, DuckAssistBot, MistralAI-User | Allowed. |
| Training | GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, meta-externalagent, Bytespider | The owner's decision. Google-Extended and Applebot-Extended don't affect Google Search, AI Overviews or Siri answers. |

- **High:** an AI search or user-triggered agent is blocked in robots rules, or gets a non-200 answer (firewall, CDN, bot protection) where a browser gets 200.
- **Medium:** the training decision is undecided while the site's terms say content may not be reused (an inference: say so); an agent the owner wants blocked is allowed.
- A block at the server, firewall or CDN is fixed in the host's or firewall's settings, never by the plugin: report where.

## 2. llms.txt

- Optional: no proven effect on ranking or citation, and Google doesn't use it. Rate a missing file **Low**. Never present it as a ranking fix.
- If served: it starts with `# <site name>`, a one-line summary, then sections listing the key pages with a short plain description each. No page that is noindex or private.
- With the HyIMPACT SEO module live, `llms_txt.enabled` serves a generated file; `llms_txt.content` replaces it with a hand-written one.

## 3. Structured data

- **High:** no Organization (or Person, or LocalBusiness) with `name`, `url` and `logo` on the home page.
- **Medium:** a key page has no WebPage type, or its main type is missing (Service, Product, Article, FAQPage only when the questions and answers are visible on the page); `sameAs` lists no official profiles; schema errors.
- **Low:** WebSite without `name`; missing `description`.
- Schema must describe what is on the page. Never mark up questions, reviews or ratings that the page doesn't show.

## 4. Answers on the page

For each key page, find its main question (what a person would ask an assistant to reach it), then check:

- The answer is in the first 100 to 150 words, in a plain sentence that stands on its own.
- Headings say what the section answers; one H1.
- Specific facts (prices, hours, areas, numbers, names) are in text, not only in images, sliders, tabs that load later or PDFs.
- Claims have a source or a named person behind them where it matters.

Rate weak answers on a key page **Medium**. Suggest the rewrite as a short before-and-after; content rewrites are applied only with the user's yes, through the page's builder.

## 5. Agent readiness

An AI agent can read and act on the site when:

- each page makes sense from its text and headings alone;
- links and buttons have clear names (no "click here", no icon-only buttons without a label);
- key information isn't hidden behind scripts, images or logins;
- the site files (robots rules, llms.txt, sitemaps) say what agents may use;
- forms have labels an agent can match to the visitor's answers.

Rate a key action an agent can't complete (unlabeled form field, icon-only button) **Medium**, the rest **Low**. If the HyIMPACT SEO module offers WebMCP tools, mention them as optional: they help agents in the visitor's browser use the site's search or contact form, and are not a ranking factor.

## Report layout (`AI-SEARCH-<YYYY-MM-DD>.md`)

```markdown
# AI search readiness: <domain>

- **Date:** <YYYY-MM-DD> · **Pages checked:** <list>
- **Scope:** reachability, readability and citability of the site. Tracking how often AI tools mention or cite the site is out of scope.

## Summary

<Three to five plain sentences.>

## Findings

| # | Finding | Where | Evidence | Rating | Fix |
|---|---|---|---|---|---|

## Not run

| Check | Why |
|---|---|

## Applied

| # | Change | Where | Re-check | Status |
|---|---|---|---|---|

## For a person

- <item>: <why, and where it's done>
```
