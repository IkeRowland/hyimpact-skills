# Local SEO fixes

Use only abilities discovery listed. Read the current value first; it is the undo.

| Fix | Ability | Target type (for the proposal) | Undo |
|---|---|---|---|
| Business type and identity (HyIMPACT SEO module live) | `hyimpact/seo-set-settings` with `settings.organization` (`type`, `name`, `location`) | `setting`, no id | Save the previous `organization` |
| Location details: address, phone, hours, geo, areas served, profile URL (module live) | `hyimpact/seo-set-settings` with `settings.locations` (one entry per location, keyed by a short slug; `page` is the location page's id) | `setting`, no id | Save the previous `locations` |
| Local business schema on one page (module not live) | `hyimpact/seo-set-schema` with `post_id` and an object with `@type` | `post`, the page's id | Read the page's schema with `hyimpact/seo-get-head` first; set it back |
| Fix a wrong address or phone in a page's text | The builder's edit ability (from its built-in skill); in the block editor, queued for a person to finalize | `post`, the page's id | Write back the text read first |
| Create a location or service-area page | `hyimpact/create-post` (`post_type: page`, `status: draft`), then the builder's build ability | `post`, no id (a new page) | Delete the draft, or leave it unpublished |
| Title and description of a location page | `hyimpact/seo-set-page-seo` with `post_id` | `post`, the page's id | Set back the values read first |

Notes:

- With the module live, prefer `locations` over hand-written schema: the plugin prints the LocalBusiness and its Location block from the same data, so the page and the markup always agree. Add the `hyimpact/location` block (or the `[hyimpact_location]` shortcode) to a location page to show its details.
- `hyimpact/seo-set-schema` ignores an object without `@type`. Always send `@type`.
- Footer and header text usually lives in the theme or a builder template, not on a page. Load the theme's or builder's built-in skill to find it; if no ability edits it, list it for a person with where it is set.
- A new page on an approval site: declare `hyimpact/create-post` with `target_type: post` and no id, and declare every other ability you'll call on the new page (the builder's write ability, `hyimpact/seo-set-page-seo`) the same way, with `target_type: post` and no id; the plugin adds the new page's id to the approved proposal, so later edits to it in the window match.

## Location page structure

Build it in the site's builder, using its built-in skill and the site's design system. Keep it accessible (one H1, logical headings, alt text, labelled links).

1. H1: `<service> in <place>`.
2. A short answer: what the business does here, for whom, and how to get in touch.
3. Address, phone, hours (the Location block where the module offers it), and directions or a map link.
4. Services offered at this location, with links to the service pages.
5. Local proof: photos of the place, the team there, local customers' words where the business has them.
6. Areas served from here.
7. A clear call to action.

Ask the user for facts you don't have (parking, landmarks, team names). Never invent them.

## For a person

- Google Business Profile, map rankings, reviews and directory listings.
- Theme or template text no ability can edit (say which screen in WordPress sets it).
- Facts about a location only the business knows.
