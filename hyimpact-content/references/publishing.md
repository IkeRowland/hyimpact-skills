# Publishing

## Which editor

Call `hyimpact/seo-check-setup` for the site's builder. Blog posts on most sites use the block editor even when pages use a builder. For an existing post, read it: Elementor and other builders mark their posts (the builder's own read ability answers), the block editor's content has `<!-- wp:` block comments.

| Post | How to write it |
|---|---|
| New post, block editor | `hyimpact/create-post` with `post_type: post`, `status: draft`, `title`, `slug`, `excerpt` and `content` as block markup (below) |
| New post, page builder | `hyimpact/create-post` as a draft with empty content, then load the builder's built-in build-page skill with `hyimpact/skill-get` and add the article through its abilities |
| Rewrite of a block-editor post | Queue the new content as the shared steps say (block-editor content is finalized by a person from the plugin's link); title, slug and excerpt with `hyimpact/update-post` |
| Rewrite of a builder post | The builder's built-in skill and its edit abilities, on a draft or revision the builder offers; never overwrite builder data with `update-post` |

## Block markup for a new post

Write each block exactly as the block editor saves it, so the editor opens it without "invalid block" warnings:

```html
<!-- wp:paragraph -->
<p>Text with a <a href="/about/">descriptive link</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">A section heading</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">A sub-heading</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>One point</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li>First step</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p>A quote.</p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->

<!-- wp:image {"id":123,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="<media URL>" alt="<alt text>" class="wp-image-123"/></figure>
<!-- /wp:image -->
```

- The post title is the H1: the content starts with a paragraph or an H2, never another H1.
- Escape `<`, `>` and `&` in text. Use only these core blocks; no scripts, iframes, inline styles or shortcodes the user didn't ask for.
- After creating the post, read it with `hyimpact/gutenberg-get-content` and `include_raw_content`: every block must come back with its name, and the headings and links must match the article. If a block doesn't parse, fix the markup with `hyimpact/update-post` on the draft (it is your own new draft, not live content).

## Fields

- **SEO:** `hyimpact/seo-set-page-seo` with `post_id`, `seo_title`, `meta_description` and `focus_keyword`. Read back with `hyimpact/seo-get-head` (`post_id`).
- **Category:** the plugin has no ability to set a post's category, so a new post gets the site's default category. Name the category the brief suggests (an existing one from the post list) and list it for a person to set in the editor before the post goes live. Never set it another way.
- **Featured image:** an existing media item the user picks (`hyimpact/list-media`), set with `hyimpact/update-post` and `featured_image_id`, with alt text set in the media library (`hyimpact/update-media`) if it has none. Upload a new image with `hyimpact/upload-media` only from a file or URL the user gives.
- **Internal links to the new article** from existing pages are edits to those pages: plan each one (page id, the sentence, the anchor) and make them through that page's editor as the table above says.

## Declaring the changes (approval sites)

One proposal for the article. Each write is one item in `changes`:

| Write | `ability` | `target_type` | `target_id` |
|---|---|---|---|
| Create the draft | `hyimpact/create-post` | `post` | none (new object) |
| Fix the draft's markup, set its featured image, publish it | `hyimpact/update-post` | `post` | none for the new post; the id for an existing one |
| SEO fields | `hyimpact/seo-set-page-seo` | `post` | none for the new post; the id for an existing one |
| Alt text on the featured image | `hyimpact/update-media` | `media` | the attachment id |
| Queued block-editor change to an existing post | `hyimpact/gutenberg-add-pending-change` | `post` | the id |
| Builder edits | the builder's ability, as its skill names it | `post` | the id |

The plugin adds the new post's id to the approved proposal once it is created, so the later writes to it match. Going live (`status: publish`) is part of the same proposal only if the user chose live before it was sent; otherwise it is a follow-up proposal after the preview.

## After publishing

- Read the live page with `hyimpact/seo-get-head` and its `url`: the title, description, canonical and robots (it must be indexable) and any schema errors.
- Record the URL, status and run id in the brief's "Published" section and the plan's "Published" table.
- If the site's sitemap or IndexNow is managed by the plugin, say the post will be picked up by them; submitting to search engines is the user's choice and not part of this run.
