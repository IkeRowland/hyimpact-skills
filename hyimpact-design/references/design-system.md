# Design system

Small enough to remember, complete enough that no page needs a new decision. Derive everything from the agreed direction.

## Colors by role

Name colors by job, never by hue. Use the six roles the plugin's brand settings know, then only the extra ones a component needs.

| Role | Job |
|---|---|
| `primary` | The main action and links |
| `accent` | One highlight; say what it is reserved for. Many themes also color links with it: see below |
| `heading`, `text` | Headings and body text on `background` |
| `dark` | Dark sections and the footer |
| `background` | The page |
| Extra: `surface`, `border`, `muted`, `on-primary`, `on-dark`, `error`, `success` | Cards and fields, lines, secondary text, text on colored areas, messages |

**Themes decide what a role colors, not you.** Setting `accent` can recolor every link, and `primary` every button. So the value you put in `primary` and in `accent` must pass 4.5:1 as text on `background` and on `surface`, and white must pass on `primary`, unless you have seen on this site that the theme uses the role elsewhere. When discovery lists `hyimpact/list-directory` and `hyimpact/read-file`, look in the theme's stylesheet for the color of `a` and of buttons before you decide. A color that only works on dark areas (a bright gold, a pastel) is an extra color for builders to use there, not the `accent` role.

### Contrast

Check every pair that will be used: text, heading, muted and link on background and on surface; on-primary on primary (and on its hover shade); on-dark and accent on dark; field borders and focus rings on what is behind them.

- **Targets (WCAG 2.2 AA):** 4.5:1 for text; 3:1 for large text (24px and up, or 18.66px bold and up) and for borders, icons and focus rings that carry meaning.
- **Formula.** For each hex channel `c = value / 255`; `L = c / 12.92` when `c <= 0.04045`, else `((c + 0.055) / 1.055) ^ 2.4`. Luminance `Y = 0.2126 R + 0.7152 G + 0.0722 B`. Ratio `(Y_lighter + 0.05) / (Y_darker + 0.05)`.
- Calculate, never estimate by eye. If your tool can run a calculation, use it for the arithmetic. Round down to one decimal: 4.46 fails.
- When a pair fails, darken or lighten the text side in small steps, keeping the hue, until it passes. Keep the brand color itself for shapes and accents.

## Type, spacing, shape

- **Type scale:** one ratio (1.2 for dense sites, 1.25 for most, 1.333 for expressive ones) from a body size of 16 to 18px. Give each step (H1 to H4, lead, body, small) a size for desktop and for phones, a line height (body 1.5 to 1.7; large headings 1.05 to 1.2), a weight and letter spacing. No text under 14px.
- **Line length:** 45 to 75 characters for reading text.
- **Spacing:** a scale in multiples of 4 (4, 8, 12, 16, 24, 32, 48, 64, 96). Say which step separates sections, which separates items in a group, and the smaller phone values. Space inside a group is always smaller than space around it.
- **Radius, borders, shadow:** at most two radii and one shadow, each with a job. "None" is a good answer.
- **Width:** content and reading widths, and the gutter on phones.

## Components and states

Cover what the site uses: primary, secondary and text buttons, links, cards, form fields, navigation, notices.

| State | Every interactive component says |
|---|---|
| Default, hover, active | What changes, with colors that still pass |
| Focus | A visible ring of at least 2px with 3:1 contrast, never removed |
| Disabled, error, success | Not shown by color alone |
| Phone | Targets at least 24 by 24px, better 44; nothing that needs hover |

Motion: which property, how long (150 to 300ms), and "no motion" when the visitor asked for reduced motion.

## DESIGN.md

```markdown
# Design system: <site>
Date · Skill and version · Direction: <name> (DIRECTION.md)

## Colors
| Role | Hex | Used for | Where it is set on this site |

## Contrast
| Pair | Ratio | Target | Result |

## Type
| Step | Font | Desktop | Phone | Line height | Weight |

## Spacing, width, radius, borders, shadow, motion

## Components and states
| Component | Default | Hover | Focus | Other |

## Rules
<do and don't, five to eight lines>

## Applied to the site
| Setting | Ability | Before | After | Read back |

## For a person
<what no ability can set, with the screen it is set on>
```

The memory (layout in [direction.md](direction.md)) holds the short version: colors with hex, the type steps, the spacing steps, one line per component, the rules.

## Applying it

Read `hyimpact/site-get-brand` first: each role's `target` says where it goes, and `null` means this theme has no place for it.

| Layer | How | Declare as |
|---|---|---|
| Brand colors and fonts (any theme) | One `hyimpact/site-set-brand` call with `colors` and `fonts` | `site`, no id |
| Business details, logo and site icon as well | `hyimpact/site-setup` with only `business` and `brand` | `site`, no id |
| A theme with its own settings (Astra, Blocksy, GeneratePress, Kadence, OceanWP, Spectra One and others) | The theme's built-in skill with `hyimpact/skill-get`, and its settings abilities | `site`, no id |
| Elementor global colors and fonts | The abilities discovery lists for Elementor's global styles, or its variables and classes when the site offers them; load the plugin's Elementor skill first | `site`, no id |
| Another builder's globals | The builder's built-in skill and the abilities it names | `site`, no id |
| Sample page | `hyimpact/create-post`, `status: draft`, then the builder's abilities | `post`, no id (new object) |

- **Dry run first** where the ability has `dry_run`, and compare its list with your plan. On an approval site the plugin counts a dry run as a change, so it is refused before approval: plan from the read abilities, then make the dry run your first call inside the approval window. If it lists something you didn't declare, stop and say so.
- `site-set-brand` warns when the theme doesn't load a font. Don't leave a font set that no page will show: pick one from the theme's choices, or list the font for a person to add and keep the current one.
- **Builder pages keep their own styles.** An Elementor site has both the theme's brand and Elementor's globals: set both, and match the names of the existing globals instead of adding near-copies. Editing an existing global changes every element that uses it: read which ones exist first and say so.
- Elements with a hard-coded color or font don't follow the globals. List the pages that have them as refinements for later; don't change them in this run.
- Type sizes, spacing, radius and states often have no site-wide setting. Set what the theme or builder offers. The rest is a rule for whoever builds pages, and `hyimpact-build` follows it.

**Undo:** `site-set-brand` with the previous values (an empty string resets a role to the theme's own). For builder globals, write the previous value back.

## Sample page

A draft called "Design sample", built in the builder the site's pages use. The title is the page's H1 where the theme prints it (look at another page); add one H1 yourself only where it doesn't. Then: a lead paragraph; H2 and H3 with body text and a link; the primary and secondary buttons; a card group; the site's contact form if it has one; a dark section with a heading, text and a button. Use neutral text such as "Heading two" and "This is body text with a link", never invented claims.

For the block editor, write the core blocks in `content` of the `create-post` call, as the editor saves them. The draft is new and yours, so it doesn't go through the queue and the preview works at once. Leave links, the primary button and plain text without color settings of their own: the sample has to show what the theme does with the brand. Elsewhere use the theme's color and font presets, not raw hex values. If the theme's palette has a color with the slug `text`, give no block a text color of its own: WordPress's `has-text-color` class makes that palette color win over it, so a white label turns dark. Use the theme's own block styles instead, and tell the user it's a theme problem. Read it back with `hyimpact/gutenberg-get-content` and `include_raw_content`; every block must come back with its name.

## Verifying

1. `hyimpact/site-get-brand` and the builder's list of globals hold the agreed values.
2. Recalculate the contrast table from the values you read back, not from the plan. This proves the values, not the page: only the page shows which color the theme gives a link or a button's label.
3. Look at the sample page if your tool has a browser: what color links, button labels and text really have and their contrast there; fonts load; sizes match; buttons and links show hover and focus; nothing overflows at 390px wide. If it hasn't, give the user the preview link and ask them to check those five things, first "are links and button labels easy to read?". Mark them "not seen" until they answer, and don't tell the user that all contrast passes on the site: say which values pass and that the page itself is unchecked.
4. When a link or label comes out in a color you didn't plan, the theme uses that role for it. Change the role's value to one that passes there, or put the text on a different role, and check again.
5. Check one existing live page the same way: a new brand can make old hard-coded colors unreadable. Say what you found.
