# WCAG 2.2 AA checks

Rate each issue's impact: **Blocker** (someone can't use a key part: an unlabeled form field, a button with no name, a keyboard trap), **Serious** (hard to use: low contrast text, wrong heading order, missing alt text on meaningful images), **Moderate** (confusing or tiring), **Minor**. Label the evidence: `pagespeed` (an accessibility audit from the run), `content` (the page read), `design` (design-system colors), `inference`.

Checks marked **(person)** can't be confirmed from page reads and PageSpeed: list them under "Needs a person" with what to test.

## Structure and landmarks

| Success criterion | Check |
|---|---|
| 1.3.1 Info and Relationships (A) | One H1; headings don't skip levels (H2 then H4); headings are real headings, not bold text; lists are lists; data tables have headers. |
| 2.4.2 Page Titled (A) | The title says what the page is. |
| 2.4.6 Headings and Labels (AA) | Headings and labels describe their section or field. |
| 3.1.1 Language of Page (A) | The page declares its language (PageSpeed: `html-has-lang`, `html-lang-valid`). |
| 1.3.1 / 2.4.1 Bypass Blocks (A) | Header, navigation, main and footer landmarks exist; a skip link to the main content (theme). |

## Text alternatives

| Success criterion | Check |
|---|---|
| 1.1.1 Non-text Content (A) | Every meaningful image has alt text that says what it shows and why; decorative images have empty alt; icons that act as links or buttons have a name; text in images is also in the page. |
| 1.2.x Media | Videos have captions; audio has a transcript (person: check the files). |

## Color and contrast

| Success criterion | Check |
|---|---|
| 1.4.3 Contrast (Minimum) (AA) | Body text at least 4.5:1 against its background; large text (24 px, or 18.66 px bold) at least 3:1. |
| 1.4.11 Non-text Contrast (AA) | Form field borders, focus indicators and icons that carry meaning at least 3:1. |
| 1.4.1 Use of Color (A) | Links in text are distinguishable without color (underline), errors aren't shown by color alone. |

Calculate contrast from the actual colors (relative luminance; ratio = (L1 + 0.05) / (L2 + 0.05)). Check text on images and gradients against the lightest part behind it (person, when you can't see it). Name both colors and the ratio.

## Forms

| Success criterion | Check |
|---|---|
| 1.3.1 / 4.1.2 Name, Role, Value (A) | Every field has a visible, programmatic label (not only a placeholder). |
| 3.3.1 Error Identification (A), 3.3.3 Error Suggestion (AA) | Errors say what is wrong and how to fix it, in text (person: submit the form with errors). |
| 3.3.2 Labels or Instructions (A) | Required fields and formats are stated. |
| 1.3.5 Identify Input Purpose (AA) | Name, email, phone and address fields have the matching `autocomplete`. |
| 3.3.8 Accessible Authentication (AA) | Logins don't need a memory test or puzzle without an alternative. |

## Links and buttons, keyboard and focus

| Success criterion | Check |
|---|---|
| 2.4.4 Link Purpose (A) | Link text makes sense on its own ("Read the pricing guide", not "click here" or "read more" without context). |
| 4.1.2 Name, Role, Value (A) | Buttons and icon links have a name (PageSpeed: `button-name`, `link-name`). |
| 2.1.1 Keyboard (A), 2.1.2 No Keyboard Trap (A) | Menus, sliders, tabs, popups and forms work with a keyboard (person: tab through the page). |
| 2.4.7 Focus Visible (AA), 2.4.11 Focus Not Obscured (AA) | Focus is visible and not hidden by sticky headers or cookie banners (person). |
| 2.4.3 Focus Order (A) | Focus follows the reading order (person). |
| 2.5.8 Target Size (Minimum) (AA) | Tap targets at least 24 by 24 px, or spaced apart (PageSpeed: `target-size`). |
| 2.5.7 Dragging Movements (AA) | Anything done by dragging has a click or tap alternative. |

## Motion and time

| Success criterion | Check |
|---|---|
| 2.2.2 Pause, Stop, Hide (A) | Sliders, carousels and animations that move for more than 5 seconds can be paused. |
| 2.3.1 Three Flashes (A) | Nothing flashes more than three times a second. |
| 2.3.3 Animation from Interactions (AAA, advisory) | Motion respects the visitor's reduced-motion setting; report as advice only. |
| 1.4.10 Reflow (AA), 1.4.4 Resize Text (AA) | The page works at 320 px wide and at 200% text size (person). |

## Report layout (`ACCESSIBILITY-<YYYY-MM-DD>.md`)

```markdown
# Accessibility review: <domain>

- **Date:** <YYYY-MM-DD> · **Standard:** WCAG 2.2 AA · **Pages:** <list>
- **Scope:** an automated and AI review, not a full conformance audit. Page checks come from PageSpeed's accessibility audits and reads of each page's content; there was no dedicated accessibility scan and no test with a keyboard or screen reader. Items under "Needs a person" must be tested by hand.

## Summary

| Blocker | Serious | Moderate | Minor |
|---|---|---|---|

## Issues

| # | Success criterion | Issue | Where | Impact | Evidence | Fix | Who |
|---|---|---|---|---|---|---|---|
| 1 | 1.1.1 Non-text Content (A) | Image has no alt text | /pricing/, hero image (media 42) | Serious | content | Alt: "<text>" | the skill can fix |

## PageSpeed accessibility

| Page | Score | Failed audits | Date |
|---|---|---|---|

## Fixed

| # | Change | Where | Re-check |
|---|---|---|---|

## Needs a person

- <criterion>: <what to test or change, and where>
```
