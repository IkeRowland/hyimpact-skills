# Starting from a theme demo

A demo gives a proven layout. The words and pictures in it are placeholders and none of them stay.

## Choose

1. `hyimpact/site-demos-list` shows the active theme's demos: type, pages, plugins needed, blockers, warnings and what an earlier import left. No demos: say so and suggest starting from a conversation. Never install or switch themes to get one.
2. Compare each with the sitemap: which pages it covers, which it has that you don't need, which you'd still build. Recommend one in two sentences and show its description. Wait for the user's choice.
3. Check the theme's license as the reference guardrails say.
4. A demo with blockers (a required plugin isn't active) can't be imported. Tell the user which plugin; a person activates it.

## Import (only on a site that isn't live)

`hyimpact/site-demo-import` creates the pages and menus, places the menus, applies the theme's design options and sets the front page. It publishes pages by default: pass `status: draft`.

1. **Choose the parts.** `pages`: only the page keys the sitemap needs, so there is less to remove. Keep `menus`, `theme_mods` and `reading` on for an empty site. If the site already has pages, a menu or a front page the user wants to keep, set those to `false`.
2. **Dry run** with exactly those inputs. Show the user what will be created and which settings change, in plain words. On an approval site the dry run is refused until the proposal is approved: plan from the demo list, then make it the first call inside the window, and stop if it shows anything you didn't declare.
3. Record the brand (`hyimpact/site-get-brand`) and the menu places (`hyimpact/menus-list`) as they are now: they are the undo.
4. After a yes, run it. Note each page key and its page id in the build plan.
5. Read `kept`, `skipped` and `warnings` in the answer and tell the user anything that matters. A page someone edited since an earlier import is kept: never overwrite it.

**A front page that is still a draft** isn't shown to visitors properly. On a site no one visits, that is fine while you build; say so, and publish the home page first when the site goes live.

## Make it the client's own

1. **The look.** The demo brings its own colors and fonts. Apply the agreed design system after the import (`hyimpact/site-set-brand`, or the `hyimpact-design` skill), then read the brand back.
2. **Theme texts.** The demo also fills theme settings such as the header button, the footer text and the copyright line. The plugin's brand abilities don't cover them: list each one for a person with the screen (Appearance > Customize) and the new text, unless the theme's built-in skill has an ability for it.
3. **Each page** goes through the page loop in [pages.md](pages.md), starting from the demo's sections instead of an empty page: keep a section only if it does a job in your outline, replace every sentence and image, remove the rest.
4. **Keep each section's own style name and the page's template** unless you can see the result. They belong together: some templates lay a see-through header with white text over the first section, so a dark opening section swapped for a light one makes the logo and menu unreadable. Never turn a dark first section light on such a page.
5. Text in square brackets, sample names, addresses, phone numbers and images from the theme's demo folder are the signs of leftovers. Look for them on every page before you show it.

## Remove what isn't needed

Demo pages the sitemap doesn't have: list them by title and id and ask, "These came with the demo and aren't in your sitemap. Shall I move them to the trash? (suggested: yes)". After a yes, `hyimpact/delete-post` for each, without `force`, so they can be restored. Then take them out of the menus. Only pages this import created; never one that was there before.

## Undo

Move the imported pages to the trash, put the menus back in their earlier places with `hyimpact/menu-assign-location`, and set the earlier brand with `hyimpact/site-set-brand`. The front page setting is put back by a person in Settings > Reading. Theme options the import changed are in its `changes` list with their earlier values: give that list to the person.
