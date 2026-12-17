# Product pages

## Writing

- **Facts only from the product, the site or the user.** Use the product's own description, attributes, dimensions, categories and the site's pages. When a useful fact is missing (size, weight, ingredients, materials, care, lead time), ask the user or leave it out. Never invent certifications, origins, awards, reviews, health claims or "best-selling".
- **Voice:** the brand voice memory, a brand file the user gives, or the site's brand settings; the store's spelling.
- **Title:** what the product is, then the detail that tells it apart (size, flavor, variant). At most 60 characters. No ALL CAPS, no keyword lists. Keep the existing title when it already does this; a title change changes the product's name everywhere, so ask about each one.
- **Short description:** one to three sentences: what it is, who it's for, the main reason to buy. It shows near the price and the add-to-cart button.
- **Long description:** what it is, what's in it or what it's made of, size and quantity, how to use, store or care for it, delivery or pickup notes from the site. Short paragraphs and lists, readable on a phone. 80 to 300 words for most products.
- **Alt text:** what the image shows, specific to the product ("Round sourdough loaf with a floured crust"), not "product image". Decorative gallery images get empty alt text.
- **SEO title:** at most 60 characters, the product's name and its main distinguishing word, then the brand when it fits. **Meta description:** 140 to 160 characters, what it is and why buy it here (pickup, delivery area, made fresh), no prices (they change).
- Never change the slug of a live product unless the user asks (its URL changes; the plugin's redirect watcher adds the redirect, and the change is checked as `hyimpact-site-architecture` does).

## Abilities

| Field | Ability | Input |
|---|---|---|
| Title, descriptions, categories, tags | `hyimpact/woocommerce-edit-product` | `id` with only the changed keys: `name`, `description`, `short_description`, `categories`, `tags` |
| Image alt text | `hyimpact/update-media` | `attachment_id`, `alt_text` |
| SEO title and description | `hyimpact/seo-set-page-seo` | `post_id` (the product id), `seo_title`, `meta_description`, `focus_keyword` |
| Product schema fields | `hyimpact/woocommerce-edit-product` | The data the schema is built from: `sku`, attributes such as Brand; GTIN and brand only from the user or the maker |

`woocommerce-edit-product` changes only the keys you pass. Never pass `regular_price`, `sale_price`, `stock_quantity`, `stock_status` or `manage_stock` in a product-page batch: those are money changes (SKILL.md, "Money changes").

The product schema is built by the plugin's SEO module from the product's data, so improving the data improves the schema. Don't write a custom schema over it. Read it back with `hyimpact/seo-get-head` and the product's `post_id`.

## Declaring the changes (approval sites)

| Write | `ability` | `target_type` | `target_id` |
|---|---|---|---|
| Product fields | `hyimpact/woocommerce-edit-product` | `product` | the product id |
| Alt text | `hyimpact/update-media` | `media` | the attachment id |
| SEO fields | `hyimpact/seo-set-page-seo` | `post` | the product id |

## Verify

After each product: `hyimpact/woocommerce-get-product` shows the new fields and the price and stock unchanged; `hyimpact/seo-get-head` with the product's `post_id` shows the SEO title, description and a `Product` piece without errors; `hyimpact/get-media` shows the alt text.

## Undo

The run record keeps each field's value before the change (descriptions under the table). Undo writes it back with the same ability and reads it again.
