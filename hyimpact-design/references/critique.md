# Design critique

Judge the page against its job and the site's own design system, not your taste. Say what works first: it is what a refinement must keep.

**The page is more than its content.** The theme's template may print the title as an extra H1 and keep the content in a column. From structure alone, say "one H1 in the content; the theme may add another", and never call a section full width.

## Principles

Score each from 0 to 4. A score needs at least one piece of evidence.

| Principle | Ask |
|---|---|
| Hierarchy | Is the most important thing the most noticeable? One H1? Can you tell the page's job in five seconds? |
| Layout and spacing | Are related things closer together than unrelated ones? Do edges line up? Does the page have rhythm, or the same gap everywhere? |
| Type | Few sizes with clear steps? Readable size, line height and line length? Fonts from the system? |
| Color | Colors used by role? The accent kept for what matters? Do text and controls pass contrast (calculate it)? |
| Consistency | Do the same things look the same: buttons, cards, headings, icons? Same as the rest of the site? |
| States and feedback | Do links, buttons, fields and menus show hover, focus, error and success? |
| Phones | Does the order still make sense in one column? Targets large enough? Nothing cut off or scrolling sideways? |
| Character | Does it look like this business, or could any name go on it? (See the signs of a generic design in [direction.md](direction.md)) |

- **4** strong, nothing to change · **3** good, small fixes · **2** gets in the way · **1** hurts the page's job · **0** broken · **not seen** no evidence (left out of the total).
- Total: the sum over the maximum for the principles you scored, for example "19 of 28, one principle not seen".

## Findings

One row per problem, most harmful first:

- **Severity:** `blocks` (a visitor can't use or read it), `hurts` (slows or confuses), `polish`.
- **Where:** the section and element, with its id when the builder gives one.
- **Evidence:** what you saw, and how: `browser`, `screenshot`, `structure` (page content and settings) or `inference`.
- **Why it matters:** the principle and the effect on this page's visitor.
- **Move:** one named refinement from [refinements.md](refinements.md) and the exact change.
- **Scope:** `page`, or `system` when the same problem will be on every page.

At most 12 findings. Group repeats ("eight cards use three different radii") into one. Leave out anything you can't tie to a principle. Copy, offer and form problems belong to `hyimpact-cro`; mention them in one line.

## CRITIQUE file

```markdown
# Design critique: <page title> (<path>)
Date · Skill and version · Seen: browser at 1440 and 390 | screenshots | structure only

## In short
<total score, two sentences>

## What works (keep)
- <two to four points>

## Scores
| Principle | Score | Evidence |

## Findings
| # | Severity | Where | Evidence | Why it matters | Move | Scope |

## Do these first
1. <three at most>

## Changed
<added after refinements: date, move, what changed, how it was checked, run id>
```
