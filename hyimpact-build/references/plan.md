# Build plan

## Is the site live?

No ability says so outright. Read the signs, then ask:

- a host name with staging, dev, test or a host's temporary domain; a "coming soon" page; the home page set to `noindex` (`hyimpact/seo-get-head` for `/`): probably not live;
- real pages, recent posts, search or visitor data: probably live.

When in doubt, treat it as live. On a live site, new pages are built as drafts beside the old ones, and menus, brand and settings change only in "go live".

## Interview

Start from the site brief; if there is none, run the `hyimpact` skill's brief first. Then ask only what a build still needs:

1. **Goal:** "What should a visitor do on this site? One main action." (suggest from the brief)
2. **Pages:** "Here are the pages I'd build and why. What's missing or not needed?" (suggest a list from the business type, below)
3. **Content:** "Which of these do you have: text, photos, logo, prices, reviews you may publish?" (suggest: "I'll write first drafts from what you tell me and mark what I don't know")
4. **Features:** forms, bookings, a store, a blog, languages. (suggest: a contact form only)
5. **Starting point:** a conversation, one of the theme's demos (name the ones the site offers), mock-ups, or sites you like. (suggest the best fit and say why)
6. **Builder:** suggest the one the site uses (`hyimpact/seo-check-setup`). If it offers several, suggest the one the client will edit in.

## Sitemap

Start small: most small businesses need 5 to 8 pages.

| Business | Usual pages |
|---|---|
| Local or trade service | Home, one page per main service, Service areas, About, Contact or Get a quote |
| Professional service or agency | Home, Services with a page per service, How we work, About, Contact, Articles |
| Restaurant, shop or venue | Home, Menu or Products, About, Visit us, Contact or Book |
| Software or product | Home, Features, Pricing, About, Contact, Help |

- **One job per page.** Two pages with the same job become one. A page no one can name a job for goes.
- **One main call to action per page**, the same words everywhere it means the same thing.
- **Short, readable paths** in lower case with hyphens; at most two levels.
- **Main menu:** at most seven items, the main action last. Legal pages go in the footer.
- **Privacy policy** and any other legal page the business needs: a page with a clear marker that the text comes from the client or their adviser. Never write legal text as if it were finished.
- **On an existing site:** list the pages that stay, change or go. Changed or removed addresses need redirects: use `hyimpact-site-architecture` for them.

## BUILD-PLAN.md

```markdown
# Build plan: <site>
Date · Skill and version · Site: live | not live (how you know) · Builder: <name>
Status: planning | building | for review | live

## Goal
<one main action, audience, success in the client's words>

## Sitemap
| # | Page | Path | Parent | Purpose | Main call to action | In menu |

## Starting point
<conversation | demo: name | mock-ups | references, each with whose it is (own or reference)>

## Look
<design direction in one line, where the design system is>

## Content
| Page | We have | We'll draft | Placeholder until the client sends it |

## Features
| Feature | How | Needs a person |

## Pages
| # | Page | Page id | Status | Last checked | Notes |

## Waiting on the client
- [ ] <item, page>

## Decisions
| Date | Decision | Why |
```

**Page status:** `planned`, `building` (created, not finished), `for review` (preview link given), `changes` (feedback being applied), `approved`, `live`. Update it right after each step; it is what a resumed build reads.

## Time

A page takes about 5 to 10 minutes of agent time plus the user's review. Say so before you start, with the number of pages.
