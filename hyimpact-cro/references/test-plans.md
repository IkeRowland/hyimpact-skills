# Test plans

## Plan layout

```markdown
# Test plan: <short name>

Date: <YYYY-MM-DD> · Page: <URL> · From: CRO-REVIEW-<date>.md, change <#>

## Hypothesis
Because <evidence from the review>, changing <element> from <control> to <variant> will <raise | lower> <measure>
for <audience>.

## Change
- Control: <exactly what the page shows now>
- Variant: <exactly what the variant shows>; nothing else differs.

## Measures
- Primary: <one conversion, for example contact form sent>, per visitor to the page.
- Guardrails: <for example bounce rate, calls, order value>; the test stops if a guardrail gets clearly worse.

## Sample and duration
- Baseline conversion rate: <rate, its source and dates | unknown>
- Smallest change worth detecting: <relative lift, for example 20%>
- Visitors needed per variant: <n> (80% power, 5% significance, two-sided)
- Daily visitors to the page: <n, source and dates | unknown>
- Expected duration: <days>, rounded up to whole weeks, at least 14 days.

## Rules
- Split visitors 50/50 at random; each visitor always sees the same version.
- Don't stop early because one version looks ahead. Decide only when the sample is reached.
- Don't change the page, the offer or the traffic sources during the test.

## Setup for the testing tool
What the person setting up the test needs: the page URL, the element (its text and where it is), the two versions,
the conversion event, the split and the planned end date.

## Result
Filled in afterwards: dates, visitors and conversions per version, the decision.
```

## Sample size

For a conversion rate `p` (as a fraction) and the smallest relative lift worth detecting `L` (for example 0.2 for 20%), the absolute difference is `d = p × L`. Visitors needed per variant, for 80% power and 5% significance:

`n = 16 × p × (1 − p) / d²`

Examples:

| Baseline rate | Lift to detect | Visitors per variant |
|---|---|---|
| 2% | 20% | about 19,600 |
| 2% | 50% | about 3,100 |
| 5% | 20% | about 7,600 |
| 5% | 30% | about 3,400 |
| 10% | 20% | about 3,600 |

Show the formula and your numbers in the plan.

## Duration

`days = n × number of versions / daily visitors to the page`. Round up to whole weeks (behavior differs by weekday) and run at least 14 days. If the result is more than six weeks, the page has too little traffic for this test: say so, and recommend making the change directly and comparing the four weeks before with the four weeks after, labeled as a before-and-after comparison, not a test.

When the baseline rate or the traffic is unknown (no Google connection), give the table above, say which numbers the user needs from their analytics, and don't guess a duration.
