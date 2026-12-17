# Accessibility fixes

Use only abilities discovery listed. Read the current value first; it is the undo.

| Fix | How | Target type (proposal) | Undo |
|---|---|---|---|
| Alt text in the media library | `hyimpact/update-media` with `attachment_id` and `alt` | `media`, the attachment id | Set back the previous alt |
| Alt text set on the page itself | The builder's edit ability for that image; in the block editor, queued with `hyimpact/gutenberg-add-pending-change` for a person to finalize | `post`, the page's id | Write back the previous value |
| Heading level or a fake heading | The builder's edit ability (change the element's heading tag); in the block editor, queued for a person to finalize | `post`, the page's id | Write back the previous tag |
| Link text ("read more") | The builder's edit ability; in the block editor, queued for a person to finalize | `post`, the page's id | Write back the previous text |
| Form field labels, required markers, autocomplete | The form plugin's built-in skill (the catalog names it) and its abilities | `form`, the form's id | Set back the previous field settings |
| Low-contrast text or button | The builder's edit ability, swapping to a color the design system already has that passes; changing the design system's own colors only with the user's yes | `post` for one page; `site` for theme or global colors | Set back the previous color |

Where alt text lives:

- **Block editor:** the image block keeps its own copy of the alt text in the page content. Fixing it in the media library doesn't change pages that already use the image: fix the page content too.
- **Page builders** (for example Elementor): an image widget usually shows the media library's alt text unless the widget sets its own. Check the widget first; fix the media library when the widget has none.
- Fixing the media library also helps every future use of the image. Do both when the page holds its own copy.

Writing alt text:

- Say what the image shows and why it is on this page, in one short sentence (under about 125 characters). Don't start with "Image of".
- Decorative images (spacers, backgrounds, images repeated in the text next to them): empty alt.
- Images of text: the same text.
- Logos: the organization's name. A logo that links home: "<name> home".
- Never guess who a person is or what a product is called: ask.

Load the builder's built-in skill before any edit inside a page; edit only through its abilities. Block-editor edits are queued and finalized by a person from a link (see "Changing the site"); say so before you start, and check them on the next run. If the builder can't change something (a theme's skip link, a slider's pause button, a plugin's markup), list it under "Needs a person" with where it is set.

## Needs a person

- Keyboard and screen-reader testing of menus, popups, sliders, tabs and forms.
- Focus visibility and order, reflow at 320 px, text at 200%.
- Captions and transcripts for videos and audio.
- Theme or plugin markup no ability can change.
- A conformance statement or legal sign-off.
