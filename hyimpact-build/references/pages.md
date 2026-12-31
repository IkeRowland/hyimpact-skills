# Building pages

## In the site's builder

| Builder | How |
|---|---|
| The block editor | `hyimpact/create-post` with `post_type: page`, `status: draft`, `title`, `slug`, `parent` and `content` as block markup. Change your own draft with `hyimpact/update-post` |
| Elementor or another supported builder | `hyimpact/create-post` as a draft with `content` left out, then the builder's built-in build-page skill (`hyimpact/skill-get`, the slug the catalog lists, for example `elementor-build-page`) and the abilities it names |
| A demo page | The builder the demo used, usually the block editor, changing the draft the import made |

- Load the builder's skill once per run. If it suggests running code or an ability discovery didn't list, leave that part out: use the abilities you have.
- The queue in the shared steps is for live block-editor pages. A draft this build made is yours to change with `update-post`; once it is live, changes go through the queue.
- **Never write a page's content twice.** Look for the page id in the build plan, then for a page with the same title or slug in `hyimpact/seo-list-pages`, before you create one.

### Block markup

Write core blocks exactly as the block editor saves them, or it will show "invalid block" warnings:

- Sections are `core/group` blocks (`tagName` `section` when it has a heading), columns are `core/columns` with `core/column`, buttons are `core/buttons` with `core/button`, questions and answers are `core/details`.
- Comment attributes and the saved classes must match: an align, color, font size or spacing in the block comment has its class or style in the HTML too. When you aren't sure, use the simpler block.
- Use the theme's color, font-size and spacing presets, not raw values, so the page follows the brand. Leave links, buttons and text on the theme's own colors where those are right; set a color only where the design differs.
- **A palette color with the slug `text`** (see `presets` in `hyimpact/site-get-brand`) breaks custom text colors: WordPress marks every block that has one with the class `has-text-color`, and that slug's own rule then overrides it, white button labels included. On such a theme give no block a text color of its own. Use the theme's default button and its own block styles for dark sections, and report it to the user as a theme problem.
- Dynamic lists (posts, products) use the builder's query or loop block, not typed-in copies.
- After every write, `hyimpact/gutenberg-get-content` with `include_raw_content`: every block comes back with its name, in order.

### The theme's frame: title, width, one H1

Your content sits inside the theme's page template. On most themes the default template prints the page title as the H1 and keeps the content in a column, so a hero with its own H1 gives two, and a "full-width" section becomes a box. This is true for page-builder pages too.

- **Choose the template when you create the page**, in `hyimpact/create-post`: `meta: {"_wp_page_template": "<template>"}`. `hyimpact/update-post` can set it later on your own draft. The plugin can't read it back: check it on the preview.
  - Elementor: `elementor_header_footer` keeps the header and footer, prints no title and runs full width. Use it for every page with a hero or full-width sections.
  - The block editor: a full-width template the theme offers, named by the theme's built-in skill, or found in the theme's files with `hyimpact/list-directory` and `hyimpact/read-file` when discovery lists them (look for `Template Name:`). HyIMPACT Theme has `templates/full-width.php`. Never guess a file name.
  - Demo pages already have theirs.
- **Full-width template:** your hero heading is the H1, and each section sets its own content width. Give the first section generous space at the top (about 96px, 80px on phones): some headers lie over it. **Default template:** the title is the H1, the content starts at H2, and sections stay in the column.
- Check it on the first preview: count the H1s and look at the width, or ask the user "How many large titles do you see at the top, and can you read the menu and the button labels?" before you build the second page.
- On a live page, changing the template changes what visitors see: plan it as its own change, and ask a person for the current one (Page > Template in the editor), because it is the undo.

## Content

- **Order of sources:** what the user gives you, the site brief, the site's own pages. Write in the brand voice.
- **Placeholders** are for anything you don't know: `[Placeholder: opening hours]`. Same form everywhere, so they can be found. Each goes on the "Waiting on the client" list.
- **Never invent** prices, numbers, results, awards, years, team members, addresses, guarantees, reviews or client names. A reviews section stays a marked empty frame, or is left out, until the client gives real ones.
- **Structure:** the first section says what it is, who it is for and what to do next. Each section has one job. The main call to action appears at the top and at the end.
- **Images:** the client's files, put in the media library with `hyimpact/upload-media` and real alt text, or existing media (`hyimpact/list-media`). Without one, leave the image out and describe the picture needed in a placeholder. Don't take pictures from other sites.
- **Forms:** use a form that exists. A new form goes through the form plugin's built-in skill. Without a form plugin, put a marked placeholder and list it for a person. Never show a fake form.

## Finish and check each page

1. **SEO fields:** `hyimpact/seo-set-page-seo` with a unique `seo_title` (about 50 to 60 characters) and `meta_description` (about 120 to 155). Read back with `hyimpact/seo-get-head` and `post_id`.
2. **Headings:** one H1, no skipped levels, headings that say something on their own.
3. **Links and buttons:** real targets. A link to a page not built yet uses the path from the sitemap and is noted; check it again after the last page. Link text says where it goes.
4. **Accessibility:** alt text; contrast from the design system's checked pairs, calculated for any new pair; labels on form fields; lists as real lists; nothing that depends on hover or color alone.
5. **Phones:** columns stack in a sensible order; no fixed widths wider than a phone; look at 390px wide if your tool has a browser, otherwise ask the user to open the preview on their phone.
6. **Leftovers:** no demo text, lorem ipsum or text from a reference; placeholders are on the list.

Report what you couldn't check as "not seen", not as passed.

## Review

Give the user the preview link, when it expires, the placeholders on the page and one or two choices you made for them. Collect feedback, repeat it back as a short list, apply it, and show the page again with a new link. Write each decision into the build plan. The link works for anyone who has it, so the user can send it to their client.

## Menus

After the pages exist:

1. `hyimpact/menus-list` for the theme's menu places, the menus now in them and whether it is a block theme.
2. `hyimpact/menu-save` creates a new menu from the sitemap: items with `title`, `type: post_type` and each page's `object_id` (no `object` field), sub-pages with `parent`. Give it a new name and don't touch the live menu.
3. **Don't place it yet.** A menu shows links to draft pages, which visitors can't open. Assign it with `hyimpact/menu-assign-location` in "go live", after its pages are published, and note `previous_menu_id` for the undo. On a site that isn't live, it can be assigned as soon as the user agrees.
4. A block theme has no menu places: its Navigation block chooses the menu, which a person sets in the Site Editor.
5. Read the saved menu back with `hyimpact/menu-get`.

## Declaring the changes (approval sites)

Send one proposal per batch of pages that can be built inside one approval window, about five pages. Drafts first; going live is a separate proposal after the client has seen them.

| Write | `ability` | `target_type` | `target_id` |
|---|---|---|---|
| Demo dry run and import | `hyimpact/site-demo-import` | `site` | none |
| Create a draft page | `hyimpact/create-post` | `post` | none (new object) |
| Change that draft, feedback included | `hyimpact/update-post`, or the builder's abilities | `post` | none for a page made in this proposal; its id otherwise |
| SEO fields | `hyimpact/seo-set-page-seo` | `post` | as above |
| Upload an image | `hyimpact/upload-media` | `media` | none (new object) |
| New menu | `hyimpact/menu-save` | `menu` | none (new object) |
| Remove a demo page | `hyimpact/delete-post` | `post` | the page id |
| Go live: publish | `hyimpact/update-post` | `post` | the page id |
| Go live: place a menu | `hyimpact/menu-assign-location` | `menu` | the menu's id |
| Brand | `hyimpact/site-set-brand` | `site` | none |

Preview links don't need approval. If the window closes before the feedback is in, propose the changes as a follow-up.

## Resuming

1. Read the build plan and the newest open run record.
2. For each page with an id, read it from the site. Gone, or changed by someone else since your last check: tell the user before going on.
3. A page in `building` may be half written: read it back, compare it with its outline, and finish it. Don't create it again.
4. Continue with the first page that isn't `approved`. Pages `for review` need a fresh preview link and an answer first.

## Undo

A draft page: move it to the trash after asking. A published page: set `status: draft` with `hyimpact/update-post`. A menu: assign `previous_menu_id` back to its place.
