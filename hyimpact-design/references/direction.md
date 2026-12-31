# Design direction

A direction is a decision in words: what the site should feel like and how type, color, layout, imagery and motion get it there. Agree it before touching anything.

## Interview

Skip every question the site brief, the brand settings or the pages already answer, and say what you took from them. Ask the rest one at a time.

1. **Who has to trust this site, and in what moment?** (suggest from the brief, for example "a homeowner with a leak, on a phone")
2. **Feel:** "Pick three words for how it should feel, and one it must never feel." (suggest from the voice)
3. **What must stay?** Logo, brand colors, a typeface, photos. (suggest: the logo and main color from the brand settings)
4. **References:** "Name one or two sites you like and one you don't, in any industry, and say what about them." (suggest: skip if none come to mind). Take the quality they describe, not the site.
5. **Constraints:** languages, image supply (real photos, or none), who will edit the site, anything the theme can't do. (suggest from what you read)

If the user says "you decide", accept it: state your assumptions in one line each and go on.

## Two or three directions that differ in kind

Start from the audience and the moment, not from a style name. For each direction write:

| Part | Say |
|---|---|
| Name and idea | Two or three plain words and one sentence: what a visitor should think in the first five seconds |
| Type | The character of the heading and body faces, real fonts the site can load, how large and tight the headings run |
| Color | Which color leads and how much of the page it covers, the neutrals, the single accent and what it is reserved for |
| Layout | Density, alignment, how sections differ from each other, what the first screen shows |
| Imagery | What kind of pictures, or what replaces them when there are none (type, diagrams, product details) |
| Motion | What moves and why, or "none". It must work with reduced motion |
| Why it fits | Two reasons that quote the brief |
| The risk | What could go wrong, honestly (for example "needs real photos to work") |

Check them against each other: if swapping the colors would make two directions the same, rewrite one. Recommend one and say why.

Offer fonts the theme or builder can already load (`hyimpact/site-get-brand` lists the theme's fonts and choices). A font it can't load needs a person to add it: say so in the direction.

## Signs of a generic design

Leave these out unless the brief gives a reason for one:

- A purple-to-blue gradient, glowing shapes or glass panels as the main idea.
- Every section centered, with a small label, a heading, a sentence and three equal cards.
- An icon in a rounded square above every card title.
- The same corner radius, shadow and padding on everything.
- A dark hero with a vague headline and two buttons.
- Stock photos of people in meetings; invented numbers, logos or quotes.
- Everything fading in on scroll.

## DIRECTION.md

```markdown
# Design direction: <site>
Date: <YYYY-MM-DD> · Skill: hyimpact-design <version> · Status: agreed with the user

## The brief in short
<audience and moment, goal, feel words, what must stay, constraints; mark assumptions>

## Chosen direction: <name>
<the table above, filled in>

## What this rules out
- <three to five things this site won't do>

## Options not chosen
- <name>: <one line, and why not>

## References
- <reference>: <the quality taken from it; whose it is>
```

## The memory

Save to the plugin memory named exactly "HyIMPACT design system", type `project`, description "Design direction and design system of this site, for HyIMPACT skills". Call `hyimpact/memory-list` first: when it exists, update it by its `id` and keep the parts you didn't change. Keep it under about 8,000 characters. Read it back.

```markdown
Format: 1
Updated: <YYYY-MM-DD> by hyimpact-design <version>
Full copy: hyimpact/<domain>/design/DESIGN.md

## Direction
<name, the idea in one sentence, feel words, one line each for type, color, layout, imagery, motion>
Never: <what it rules out>

## System
<"Not written yet" until the design system is agreed, then the tables in design-system.md, shortened>
```

If the site's format number is higher than 1, read it as plain text and don't overwrite it. If the plugin refuses the save, keep the local copy, say so and carry on.
