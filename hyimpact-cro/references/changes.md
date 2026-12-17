# Making conversion changes

## Pages

| Page built with | How to change it |
|---|---|
| The block editor | Queue the change with `hyimpact/gutenberg-add-pending-change` as the shared steps say; load the plugin's built-in Gutenberg skill for the steps. A person finalizes it from the link; mark the step `queued` and verify on the next run |
| Elementor or another supported builder | Load the builder's built-in build-page or integration skill with `hyimpact/skill-get` and use its edit abilities for the one element that changes (for Elementor, edit the widget's settings, never rewrite the page's data) |
| A builder the plugin doesn't support | Don't change it: list the change for a person |

- Change only the elements in the plan: the headline text, the button text and link, a trust line, a section's order. Keep the builder's styles and classes; take any new color from the design system.
- Phone links use `tel:` with the number in international form; email links `mailto:`.
- Read the page back after each change and compare the changed element and its neighbors with what you read before.

## Forms

Load the form plugin's built-in integration skill (for example `cf7-integration`) with `hyimpact/skill-get` and use its abilities:

| Form plugin | Read | Change |
|---|---|---|
| Contact Form 7 | `hyimpact/cf7-get-form` | `hyimpact/cf7-edit-form` (only the keys you pass change: `form` for the fields and button, `messages` for errors and the confirmation, `mail` for the notification) |
| Gravity Forms, WPForms, Fluent Forms, Formidable, Ninja Forms | The plugin's get-form ability, as its skill names it | Its edit-form or field abilities, as its skill names it |

- Keep the field names (keys) of fields you don't remove: notifications and integrations use them.
- Removing a field: check the notification and any integration don't depend on it (read the mail settings first).
- Never change the notification recipient unless the user asks, and never remove consent or privacy text.
- In Contact Form 7 the form template is text: change only the lines for the fields in the plan, and keep every tag you don't change exactly as it was.

## Testing a changed form

`hyimpact/form-test-submit` with the form plugin and form id sends one test entry through the plugin's own submission code, so validation and notification emails run as they would for a visitor. Ask first, and say the notification will go to the form's real recipient. Then:

- `submitted` true and no `errors`: the form works. Note what each email did.
- `errors`: compare with the change you made. Undo the change if it caused them.
- `hyimpact/form-test-cleanup` with the `entry_id` when one was returned.

The plugin allows 10 form tests an hour per site and refuses payment forms.

## Declaring the changes (approval sites)

| Write | `ability` | `target_type` | `target_id` |
|---|---|---|---|
| Queued block-editor change | `hyimpact/gutenberg-add-pending-change` | `post` | the page id |
| Builder element edit | the builder's ability, as its skill names it | `post` | the page id |
| Form change | the form plugin's edit ability | `form` | the form id |
| Test entry | `hyimpact/form-test-submit` | `form` | the form id |
| Test entry cleanup | `hyimpact/form-test-cleanup` | `form` | the form id |

## Undo

Keep the value you read before each change in the run record (for a form, the whole `form` text before the change, under the table). To undo, write it back with the same ability and read it again.
