# Speed fixes the plugin supports

Use only abilities discovery listed. Several of these work through a specific cache plugin or builder: `hyimpact/seo-check-performance` and `hyimpact/seo-check-setup` say which the site uses. If an ability refuses because the site's cache plugin or builder isn't supported, list that fix for a person; never work around it.

| Fix | Ability | Works with | Target type (proposal) | Undo |
|---|---|---|---|---|
| Preload the LCP image on a page | `hyimpact/seo-set-lcp-preload` with `action: add`, `path` and `image_url` (the LCP element from the run) | any; finds the image itself on Elementor pages | `setting`, no id (call with `path`, not `post_id`) | Same ability, `action: remove`, same `path` |
| Width and height on images (layout shift) | `hyimpact/seo-fix-image-dimensions` with `paths` | LiteSpeed Cache and Elementor | `post`, no id | No undo ability: the page builder's revisions keep the previous version (a person restores it); `scope: elementor` limits it to Elementor |
| Lazy loading, CSS and JavaScript minify and defer, WebP, font display, missing image sizes | `hyimpact/seo-configure-performance` with `preset: balanced` (or `custom` and named `settings`) | LiteSpeed Cache | `setting`, no id | Same ability, `preset: custom`, `settings` set back to the values `seo-check-performance` showed before |
| Unused CSS removal | `hyimpact/seo-configure-performance` with `preset: aggressive` | LiteSpeed Cache connected to QUIC.cloud | `setting`, no id | As above |

Rules:

- **One fix at a time,** smallest first: an LCP preload on one page, then image dimensions, then a `balanced` preset. Use `aggressive` only after `balanced` was kept, and only with the user's yes: it can break layouts.
- **Preload only an image LCP element.** When the run's LCP element is text, skip the preload.
- **Never exclude a page's LCP image from preload** or lazy-load it: lazy loading must skip the first image on the page.
- **Cache purges** come with these abilities (`purge_cache`, default on). On an approval site they are part of the declared change, not a separate one.
- **No code, no files, no hosting.** Server, CDN, PHP version, database and theme code changes are for a person.

## Keep or roll back

Compare the page's lab run after the fix with the baseline, same device.

- **Roll back** if LCP got more than 10% slower, CLS rose by more than 0.05, TBT rose by more than 30%, the performance score dropped by more than 5 points, or the page no longer renders (errors, missing head, blank content).
- **Keep** otherwise. A change smaller than the run-to-run noise (about 5%) is "no clear change": keep it if it is a standard fix (dimensions, preload), and say so.
- Lab runs vary. When a result is close to a limit, run the page once more and use the better of the two, and say you did.
- After a rollback, measure again to confirm the page is back to its baseline.

## For a person

- Hosting: slow server response, no page cache at the host, an old PHP version, a CDN.
- Heavy third-party scripts (chat, tag managers, embeds) the site owner chose: list them with their cost.
- Page rebuilds: sliders above the fold, huge pages, heavy builder add-ons.
- A cache plugin the plugin can't configure: name the settings to change in that plugin's screens.
