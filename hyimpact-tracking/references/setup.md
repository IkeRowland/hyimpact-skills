# Setting up and fixing tracking

## Order of changes

Skip what is already right.

1. Cookie banner settings, then the consent module live.
2. Cookie scan, then the services and cookies it found.
3. Google Analytics: property and measurement ID.
4. Tag Manager, if the user wants it.
5. Google Ads ID and Search Console verification, if the user gave them.
6. Google module live, if it isn't.
7. Events.
8. Cookie policy page, as a draft.
9. Check again: `hyimpact/google-check-tags`, then the visitor's view.

If the Google module is already live, a tag prints the moment its ID is saved: the banner must be live first.

## Abilities and approval types

On an approval site declare each change with exactly this type and no id.

| Change | Ability | `target_type` |
|---|---|---|
| Tag IDs, verification tokens, excluded roles | `hyimpact/google-set-tags` | `setting` |
| Analytics property, measurement ID, custom dimensions | `hyimpact/google-ga4-setup` | `setting` |
| Tag Manager container | `hyimpact/google-gtm-setup` | `setting` |
| Search Console property and sitemap | `hyimpact/google-gsc-setup` | `setting` |
| Settings imported from Site Kit or Complianz | `hyimpact/google-import-run`, `hyimpact/consent-import-run` | `setting` |
| Cookie scan, cookie list | `hyimpact/consent-scan`, `hyimpact/consent-set-inventory` | `setting` |
| Cookie policy page | `hyimpact/consent-write-policy` | `setting` |
| Module on, off or shadow | `hyimpact/modules-set`, `hyimpact/modules-switch-over` | `site` |
| Banner, services and event settings | `hyimpact/settings-set` | `site` |

## Google Analytics

- **The user has an ID, or the plugin can't connect:** `hyimpact/google-set-tags` with `ga4_id`. Read the ID back to the user before you save it.
- **Google is connected with Analytics access:** read `hyimpact/google-ga4-status` (`refresh: true` once). A property found for this site: `hyimpact/google-ga4-setup` with that `property`. None found: ask which account, then `create: true` with `account`. Creating makes a new property in the user's Google account. The plugin can't delete it, so say that before asking for the yes.
- A different ID already in the tags is kept unless you send `replace_tag: true`. Replacing it starts a new history in Analytics: ask first and say so.
- `custom_dimensions: "hyimpact"` adds the fields that say which form or link an event came from. Offer it when events are on.

## Tag Manager

Suggest it only when the user already uses it or needs tags from several companies. For Analytics and form events alone, the plugin's own tags are enough and simpler.

- `hyimpact/google-set-tags` with `gtm_id`, or `hyimpact/google-gtm-setup` when connected.
- A new container is empty: nothing is measured until someone adds tags and publishes it.
- Analytics is sent either from the container or from the plugin. If the container sends it, clear `ga4_id` with an empty string.

## Google Ads and Search Console

- `ads_id` is the part that starts with `AW-`. Conversion labels go in `ads_labels`, one per event, from the user's Ads account.
- `gsc_meta` and `gsc_files` replace the whole list: send the old entries too.

## Going live and conflicts

- `hyimpact/modules-set` refuses `live` while another plugin does the same job. Never use `force` to get past that.
- Moving from Site Kit or Complianz: show the user `hyimpact/google-import-scan` or `hyimpact/consent-import-scan` first, import what they agree to, then `hyimpact/modules-switch-over` with `dry_run: true` and read its checks to them. It deactivates the old plugin. When `blocking` is true, the site loses something: say what, and go on only with a clear yes.
- While Site Kit is the source of the Google data (`source: site_kit`), switching it off also ends Search Console and Analytics data in the plugin. Say so before you suggest it.
- Keeping the other plugin is a good answer when it works. Fix gaps there by giving the steps.
- On an approval site, a dry run of an ability that can change the site may be refused too. Then say what you couldn't preview, and put the change in the proposal.

## Events

The plugin sends events for the form plugins, contact links and shop it finds (`providers` in `events`). Settings live in module `google`, through `hyimpact/settings-set`:

| Setting | Meaning |
|---|---|
| `events` | On or off |
| `event_names` | `ga4` sends `generate_lead` and `contact`; `site-kit` keeps Site Kit's names; `auto` picks. Changing names breaks comparisons with earlier data: ask |
| `ads_labels` | Event name to Google Ads label |
| `ai_referrals` | Marks visits from AI assistants |
| `enhanced_conversions` | Sends visitors' email addresses and phone numbers to Google in scrambled form. Off unless the user asks for it, their privacy policy says so and consent is in place |

Marking an event as a key event is done by a person: in Google Analytics, open Admin > Events and mark the event as a key event. It has to arrive once before it is listed.

## Cookie banner

You suggest; the user and their adviser decide. Settings live in module `consent`, through `hyimpact/settings-set`.

| `profile` | What visitors get | Usual fit |
|---|---|---|
| `optin` | Only necessary cookies until they accept | Visitors from the EU, the UK or several regions. The safe choice when unsure |
| `optout` | Cookies run; a clear way to refuse | Regions whose law lets visitors opt out, such as some US states |
| `notice` | A notice only | Only when an adviser said so |

- `regions` sets a different profile per country. Without it, everyone gets `profile`.
- `consent_mode`: `advanced` lets Google tags send cookieless pings before consent; `basic` loads them only after consent. When the user wants nothing sent before consent, use `basic`.
- `blocker` holds back known services (maps, video, pixels). A service the scan lists under `unlisted` loads before consent until it is in `services`. `services` is replaced as a whole: send the existing entries as well.
- Banner texts are short and plain; reject is as easy as accept.
- Give each cookie in `review` a category and a purpose only when you know what it is. Otherwise ask the user or leave it for them.

Cookies that scripts set in the browser are found only by the browser scan at HyIMPACT > Consent > Services & cookies. That step is for a person.

## Cookie policy page

`hyimpact/consent-write-policy` with `dry_run: true` says what it would do; then `dry_run: false` makes a draft. A page someone edited is kept: never send `overwrite` unless the user asks. The user reads and publishes it, then its address goes into `cookie_policy_url`. If `hyimpact/consent-get-policy` says the change is `material`, asking every visitor again is the user's decision.

## Undo

| Change | Put back |
|---|---|
| Tags | `hyimpact/google-set-tags` with the values read before; an empty string or empty list clears a field |
| Module | `hyimpact/modules-set` with the mode it had |
| Settings | `hyimpact/settings-set` with the values read before |
| New Analytics property or Tag Manager container | Clear the ID on the site; the user deletes the property or container in Google |
| Draft policy page | Leave it unpublished, or the user deletes it |
| Switched-over plugin | A person activates it again in Plugins; the HyIMPACT module then steps back by itself |

Data that wasn't collected can't be recovered: before you turn a tag off, say which reports will have a gap.
