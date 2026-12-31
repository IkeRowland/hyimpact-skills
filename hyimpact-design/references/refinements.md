# Refinements

One move at a time, on one page or section. Each move has a limit so it doesn't turn into a redesign.

## The moves

| Move | Does | Doesn't |
|---|---|---|
| **Polish** | Aligns edges, evens out spacing to the scale, matches buttons, cards and radii to the system, fixes stray sizes and colors | Change the layout or the message |
| **Bolder** | Makes one thing clearly dominant: a larger H1 step, stronger contrast between sizes, a full-color or full-width section, more space around the key message | Make everything louder |
| **Quieter** | Fewer colors, borders, shadows and weights; more space; the accent only on the main action | Remove content |
| **Typography** | Puts text on the type scale; fixes line height, line length, weights and heading order | Add a third font |
| **Color** | Assigns colors by role, fixes contrast, frees the accent for what matters | Add a color the system doesn't have |
| **Layout** | Regroups and reorders sections, varies repeated card rows, uses alignment and width to show importance | Drop sections without asking |
| **Responsive** | Order, spacing, type sizes and targets on phones and tablets | Change the desktop design |
| **States** | Hover, focus, active, error and success, as the system says | Rely on color alone |
| **Motion** | One purposeful transition or entrance; none under reduced motion | Animate text people are reading, or loop |

Keep the words, links, form, headings' meaning, images' alt text and anything a tracking tool may depend on (ids and classes) unless the plan says otherwise.

If the move needs a new color, size or component: write the change to the design system as its own item ("add a 56px heading step; used on the home page only"), say which pages it touches, and get a yes. Update DESIGN.md and the memory after it is applied.

## The draft copy

For a live page:

1. Read the whole page and keep it for the undo: `hyimpact/gutenberg-get-content` with `include_raw_content`, or the builder's full read (for Elementor, `hyimpact/elementor-get-content` with its full-dump option). Save it next to the run record as `hyimpact/<domain>/runs/<run id>-before.md` when it is long.
2. `hyimpact/create-post`: `status: draft`, the title "<title> (design draft)", its own slug. For a block-editor page, `content` is the page's markup with your change in it. For a builder page leave `content` empty and write the changed tree with the builder's abilities (for Elementor, `hyimpact/elementor-set-content`).
3. The draft gets the theme's default page template, and the plugin can't read which one the live page has. On a default template the title shows above the content and a "full-width" section stays inside the theme's column, so plan the move for that column. When a move needs the full width, plan the template as its own change: ask a person which one is set now (Page > Template in the editor), because that is the undo. If the live page uses another template, say how the draft will differ.
4. Read the draft back, then `hyimpact/preview-link` for it. Give the user both addresses and a list of what changed. The link works for an hour; make a new one when asked.
5. Change the draft until the user is happy. Look at it yourself at 1440 and 390 pixels wide when your tool has a browser.

For a page that is still a draft made by a HyIMPACT skill, change it in place: no copy is needed.

## Applying to the live page

| Page built with | How |
|---|---|
| The block editor | Queue the agreed blocks with `hyimpact/gutenberg-add-pending-change` as the shared steps say. A person finalizes it from the link. Load the plugin's built-in Gutenberg skill for the steps. The queue replaces the whole page and takes core blocks only: if the page holds any other block, don't queue it; give a person the exact editor steps, with the draft as the model |
| Elementor or another supported builder | Load its built-in skill and edit only the elements that changed, by id. Don't write the draft's whole tree over the live page |
| A builder the plugin doesn't support | Leave the draft and list the changes for a person |

Before applying, read the live page again. If it changed since you copied it, stop, show the difference and redo the draft.

## Declaring the changes (approval sites)

| Write | `ability` | `target_type` | `target_id` |
|---|---|---|---|
| Draft copy | `hyimpact/create-post`, and the builder's write ability | `post` | none (new object) |
| Queued block-editor change | `hyimpact/gutenberg-add-pending-change`, `hyimpact/gutenberg-enable-batch-finalization` | `post` | the live page's id |
| Builder edit | the builder's ability, as its skill names it | `post` | the live page's id |
| Design-system change | as [design-system.md](design-system.md) says | `site` | none |
| Move the draft copy to the trash | `hyimpact/delete-post` (never with `force`) | `post` | the draft's id |

First proposal: the draft copy. Second, after the client has seen it: the live change and the draft's removal.

## Verify and undo

- Read the live page back: only the planned elements differ from what you read before; heading order, links, alt text and the form are the same.
- Recalculate contrast for every pair the move touched.
- Undo: write back the values you read before, through the same ability, and check again.
