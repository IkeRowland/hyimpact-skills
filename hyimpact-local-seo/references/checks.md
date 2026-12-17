# Local SEO checks

Rate each finding **High** (wrong or conflicting address or phone, no local business schema, a location without a page), **Medium** (incomplete schema, missing hours, thin location page) or **Low** (format differences, polish). Label its evidence: `content`, `schema`, `settings`, `inference`.

## Name, address and phone (NAP)

- **Reference:** the details the user confirmed, as on the Google Business Profile.
- **Same means same facts.** "St." and "Street", or a phone number written with and without its country code, are the same facts in different formats: **Low**, only if the formats vary across the site. A different number, street, suite, postcode or business name is **High**.
- Check every place: header, footer, contact page, about page, location pages, schema, any Location block or shortcode, and form notification text the visitor sees.
- Old addresses or numbers on pages that are still published are **High**.
- Report each mention as a row: where, what it says, matches (yes/no).

## Local business schema

On the page for each location (the home page for a single-location business):

- `@type`: the most specific LocalBusiness type that fits (for example `Bakery`, `Dentist`, `Plumber`), else `LocalBusiness`.
- Required for local results: `name`, `address` (`streetAddress`, `addressLocality`, `postalCode`, `addressCountry`). Missing: **High**.
- Recommended: `telephone`, `openingHoursSpecification`, `geo`, `url`, `image`, `priceRange`, `sameAs` with the Business Profile URL first. Missing: **Medium**.
- Service-area business without a public address: `areaServed` instead of a street address; don't publish a home address.
- Every value must match the reference and the visible page. Hours in schema must match the hours on the page, including holiday hours.
- Never add reviews or ratings to schema unless the page shows them and they are the business's own.

## Location and service-area pages

For each real location or main service area:

- Its own page, linked from the menu or a locations page. Missing: **High** for a location with its own address, **Medium** for a service area.
- Unique content: what is offered there, who works there, directions, parking, landmarks, local photos. Pages that differ only by the town name are thin: **Medium**.
- The address, phone and hours for that location, matching its schema.
- Title and description name the service and the place.

## Report layout (`LOCAL-SEO-<YYYY-MM-DD>.md`)

```markdown
# Local SEO: <domain>

- **Date:** <YYYY-MM-DD>
- **Business:** <reference name> · <reference address or "service area: <areas>"> · <reference phone>
- **Scope:** the website only. Google Business Profile, map rankings, reviews and directory listings are out of scope.

## Summary

## Name, address and phone

| Where | Says | Matches |
|---|---|---|

## Findings

| # | Finding | Where | Evidence | Rating | Fix |
|---|---|---|---|---|---|

## Not run

## Applied

| # | Change | Where | Re-check | Status |
|---|---|---|---|---|

## For a person
```
