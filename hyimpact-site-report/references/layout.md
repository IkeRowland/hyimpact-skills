# Report layout

## Order and wording

1. **In short:** three to five sentences. The most important result first, good or bad. Then what is missing, if it changes how to read the rest.
2. **Key numbers:** four at most: clicks from Google, visitors, results (key events), main content shows (LCP) for real visitors. A missing one says "No data" and why.
3. **Search**, 4. **Visitors and results**, 5. **Speed**, 6. **What changed on the site.**
7. **What to do next:** one to three steps, each tied to a number or gap in the report, with the skill that does it.
8. **What is missing:** each gap, the reason, and how to close it.
9. **Sources and dates:** one row per source.

Write for someone who doesn't know the terms: "clicks from Google", "visits", "results such as form entries". Explain a term once in a few words. No praise, no blame. Leave a section's table out when the whole source is missing, and write one line that says so. Write numbers the way the reader's country does, the same way everywhere.

## Markdown file

```markdown
# Site report: <site name>, <period in words>
<domain> · <first day> to <last day>, compared with <first day> to <last day> · Made <date> · Skill and version

<portal line, only on a paired site>

## In short

## Key numbers
| | This period | Before | Change | Source |

## Search
| | This period | Before | Change |
Source: Google Search Console, <dates>

| Week | Clicks from Google |

### Top searches
| Search | Clicks | Times shown | Average position |

### Top pages in Google
| Page | Clicks | Times shown |

## Visitors and results
<same pattern: totals, where visits came from, top landing pages, results by name>

## Speed
| Page | Main content shows | Reaction to a tap | Layout shift | Lab score, date |

## What changed on the site
| Date | What was done | How many |

## What to do next
1. <step>, because <number or gap>. Skill: `<name>`

## What is missing
- <what>: <why>. <how to close it>

## Sources and dates
| Source | Period asked for | Period received | Notes |
```

## HTML file

Fill in the page below with the same content as the Markdown file. Rules:

- **Escape all text** that comes from the site or from Google (names, page titles, addresses, searches): `&` becomes `&amp;`, `<` becomes `&lt;`, `>` becomes `&gt;`, `"` becomes `&quot;`. A search can hold anything a stranger typed.
- No scripts, no links to other sites, no fonts, images or styles from another server. Page addresses are plain text.
- Keep the styles as they are. The accent color may be the site's main brand color from `hyimpact/site-get-brand` when its contrast with white is at least 4.5 to 1; otherwise keep the one given.
- Set `lang` to the language you write the report in.
- **Bars:** the longest bar is `100%`; each other bar is its value divided by the largest, in whole percent. The number always stands beside the bar.
- Repeat the parts marked "repeat", remove the ones that don't apply, and leave no `[...]` behind.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'">
<title>Site report: [site name], [period]</title>
<style>
:root { --accent: #1d5fae; --ink: #1b2330; --soft: #566070; --line: #d9dee6; --tint: #f4f6f9; }
* { box-sizing: border-box; }
body { margin: 0; background: #fff; color: var(--ink); font: 16px/1.55 system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif; }
main { max-width: 860px; margin: 0 auto; padding: 40px 24px 64px; }
h1 { font-size: 30px; line-height: 1.2; margin: 0 0 6px; }
h2 { font-size: 21px; line-height: 1.3; margin: 44px 0 10px; padding-top: 14px; border-top: 2px solid var(--accent); }
h3 { font-size: 16px; margin: 26px 0 6px; }
p, li { max-width: 68ch; }
.meta, .source { color: var(--soft); font-size: 14px; }
.note { background: var(--tint); border: 1px solid var(--line); border-radius: 6px; padding: 12px 16px; }
.numbers { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; margin: 16px 0; padding: 0; list-style: none; }
.numbers li { border: 1px solid var(--line); border-radius: 6px; padding: 14px 16px; }
.numbers span { display: block; font-size: 14px; color: var(--soft); }
.numbers strong { display: block; font-size: 28px; line-height: 1.25; }
.scroll { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; margin: 10px 0 4px; font-size: 15px; }
th, td { text-align: left; vertical-align: top; padding: 8px 10px 8px 0; border-bottom: 1px solid var(--line); overflow-wrap: anywhere; }
thead th { font-size: 13px; color: var(--soft); overflow-wrap: normal; }
tbody th { font-weight: 400; }
.n { text-align: right; white-space: nowrap; font-variant-numeric: tabular-nums; }
.bar { width: 55%; }
.bar i { display: block; height: 14px; margin-top: 4px; min-width: 2px; background: var(--accent); border-radius: 0 4px 4px 0; }
@media (max-width: 480px) { main { padding: 24px 16px 48px; } h1 { font-size: 25px; } .bar { width: 40%; } }
@page { margin: 16mm; }
@media print {
  body { font-size: 11pt; }
  main { max-width: none; padding: 0; }
  h2, h3 { break-after: avoid; }
  tr, table, .numbers li, .note { break-inside: avoid; }
  .numbers { grid-template-columns: repeat(4, 1fr); }
  thead { display: table-header-group; }
  .scroll { overflow: visible; }
  .bar i { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
}
</style>
</head>
<body>
<main>
<header>
<h1>[Site name]: [period in words]</h1>
<p class="meta">[domain] · [first day] to [last day], compared with [first day] to [last day] · Made on [date]</p>
</header>

<!-- only on a paired site -->
<p class="note">This site is managed in an Agency Portal. The portal holds the official client report; this one is made from the site's own data.</p>

<h2>In short</h2>
<p>[three to five sentences]</p>

<ul class="numbers">
<!-- repeat, four at most -->
<li><span>[Clicks from Google]</span><strong>[412]</strong><span>[388 before, +6%]</span><span>[Search Console, 1 to 30 Nov]</span></li>
</ul>

<h2>Search</h2>
<!-- repeat this table block for every table; first column of each row is a th -->
<div class="scroll"><table>
<thead><tr><th scope="col">Measure</th><th scope="col" class="n">This period</th><th scope="col" class="n">Before</th><th scope="col" class="n">Change</th></tr></thead>
<tbody>
<tr><th scope="row">[Clicks from Google]</th><td class="n">[412]</td><td class="n">[388]</td><td class="n">[+6%]</td></tr>
</tbody></table></div>
<p class="source">Source: [Google Search Console, dates received]</p>

<h3>Clicks from Google, week by week</h3>
<div class="scroll"><table>
<thead><tr><th scope="col">Week</th><th scope="col">Compared with the best week</th><th scope="col" class="n">Clicks</th></tr></thead>
<tbody>
<!-- repeat -->
<tr><th scope="row">[1 to 7 Nov]</th><td class="bar"><i style="width:[87]%"></i></td><td class="n">[96]</td></tr>
</tbody></table></div>
<p class="source">Source: [Google Search Console, dates received]</p>

<h2>Visitors and results</h2>
<h2>Speed</h2>
<h2>What changed on the site</h2>
<h2>What to do next</h2>
<h2>What is missing</h2>
<h2>Sources and dates</h2>
</main>
</body>
</html>
```

A week with fewer than seven days (the start or end of the month) says how many days it has, so nobody reads it as a drop.
