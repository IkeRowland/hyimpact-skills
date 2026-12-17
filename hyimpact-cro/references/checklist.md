# Conversion checklist

Score each item pass, weak or fail for every page, form or popup reviewed, with evidence (a quote, a count or where on the page). "Weak" means present but likely to lose people.

## Pages

### Message

- M1 The first screen says what the business offers, for whom, and why choose it, in words the audience uses. Quote the headline.
- M2 The page keeps the promise of its search title and description and of the link or ad that leads to it.
- M3 One main goal per page; the page doesn't split attention between unrelated offers.
- M4 Benefits come before features; specifics beat superlatives ("ready by 8 am" beats "fast").

### Call to action

- C1 One primary call to action on the first screen, saying what happens ("Order for pickup", "Get a quote"), not "Submit" or "Learn more".
- C2 The call to action repeats after the main sections on long pages, and at the end.
- C3 It stands out from everything else on the page (color, size, space) and meets contrast rules.
- C4 Phone numbers are tap-to-call links; email addresses are links.

### Trust

- T1 Real proof near the call to action: reviews or testimonials with names, client logos, numbers the business can back, awards, years in business.
- T2 Who is behind the business: an about link, a real address or service area, a named person where it fits.
- T3 What happens next and when ("We reply within one working day").
- T4 Risk reducers where they are true: guarantees, free cancellation, clear prices or a price range.

### Friction

- F1 No surprise: price, delivery area, minimums and lead times are stated before the form, not after.
- F2 Nothing pulls people away from the goal at the decision point (auto-playing media, popups on arrival, links out of the funnel).
- F3 The page loads fast on mobile (LCP 2.5 s or less) and nothing shifts while it loads.

### Mobile

- P1 The headline and call to action are visible on a phone without scrolling.
- P2 Tap targets are at least 24 by 24 CSS pixels with space between them; text is at least 16 px.
- P3 Nothing is wider than the screen; tables and images fit.

## Forms

- FO1 Only the fields needed to reply; each optional field justified. More than five fields on a first contact form is weak.
- FO2 Every field has a visible label (not only a placeholder) and the required ones are marked.
- FO3 The right input types: email, tel and number fields bring up the right phone keyboard.
- FO4 The button says what happens ("Send my order request"), not "Submit".
- FO5 Clear error messages next to the field, in plain words.
- FO6 A confirmation that says what happens next, and when.
- FO7 Entries reach someone: the notification goes to a real address (shown in the form's mail settings). Checked by a test entry only with the user's yes.
- FO8 Spam protection that doesn't block people (no puzzles before the first submit where a quiet check works).
- FO9 Privacy: a short note on how the details are used, with a link to the privacy page; consent boxes only where the law needs them and never pre-ticked.

## Popups

- PO1 Not on arrival: after a delay, scroll depth or exit intent; never covering the first screen on mobile.
- PO2 One clear offer that fits the page; easy to close with a visible close button and the Escape key.
- PO3 Shown at most once per visit and not again after it's closed or completed.

Popups are reviewed from the page content and the builder that makes them. The plugin has no popup abilities of its own; change a popup only when its builder's skill offers edit abilities for it.

## Ranking

- **Expected effect:** high for fails on M1, C1, FO1, FO7 and F1 on a page with traffic; medium for trust and mobile fails; low for polish. Raise one level when Google data shows the page gets traffic but few key events.
- **Effort:** low for text and settings changes; medium for new sections or form restructuring; high for new proof the business must gather (reviews, case studies).
- Rank by effect, then by lower effort. Mark changes that are clear fixes (do now) and those worth testing (a new headline, offer or layout on a page with enough traffic).

## Review layout

```markdown
# Conversion review: <site name>

Date: <YYYY-MM-DD> · Goal: <conversion> · Pages: <list> · Evidence: page and form content, PageSpeed (<date> or not run),
Google data (<range> or not connected)

## Summary
Three sentences: what stops visitors converting, and the three changes to make first.

## Results
| Item | <Page 1> | <Page 2> | <Form> |
|---|---|---|---|
| M1 | pass: "<headline>" | fail: no offer on first screen | — |

## Changes ranked
| # | Change | Where | Checklist item | Expected effect | Effort | Do now or test |
|---|---|---|---|---|---|---|

## Not run
Checks that didn't run, with the reason.

## Changed
Filled in after changes: what, where, how it was checked, what to watch and when.
```
