---
name: email-ab-test-plan
description: Plans an email A/B test that can actually produce an answer, with one change, a metric tied to the goal, a sample size check, a fixed decision rule written in advance, and a log of results, and explains when a list is too small to test. Use when someone asks "how do I A/B test my emails", "split test subject lines", "which version won", "is this result significant", "how many subscribers do I need to test", or wants to test send times, offers, layouts or calls to action.
license: MIT
---

# Email A/B Testing Plan and Sample Size Check

Most email tests end with a "winner" that is just noise: a few extra clicks on one side of a small list. Then the team repeats the "lesson" for a year. This skill plans tests that can give a real answer, or tells the user honestly that their list is too small for this test and what to do instead. The agent plans and analyses. Setting up the test in the platform and sending it are the user's steps, or the agent's only with explicit approval.

## Start from a question worth answering

Ask the user what decision the test will change. Good test questions:

- Does naming the product in the subject get more clicks than a benefit-led subject?
- Does a single call to action beat three links for this newsletter?
- Does a plain-text style email get more replies than a designed one?
- Does a free shipping offer produce more orders than a percentage discount for this segment?

Weak questions: "Which colour button wins?" on a list of 800. Tiny changes need huge samples to detect.

## Write the plan before sending

```text
Question:        Does a plain-text layout increase clicks on the weekly newsletter?
Change (only):   Layout. Same subject, preview, content, links, send time.
Audience:        Engaged segment, randomly split 50/50 by the platform
Primary metric:  Unique click rate (unique clickers / delivered)
Guard metrics:   Unsubscribe rate, complaint rate
Minimum sample:  see the size check below
Decision rule:   Adopt B only if it beats A by the planned margin with the interval clear of zero; otherwise keep A
Repeat:          Run twice on two issues before changing the template
```

Writing the rule first stops anyone from picking the metric that happened to look good afterwards.

## Pick the metric for the goal

- Subject and preview tests: clicks or the goal action, not opens. Some mail apps register opens automatically, which hides real differences.
- Content and layout tests: unique clicks, or clicks on the main call to action.
- Offer tests: orders and revenue per recipient, from store data, over a fixed window.
- Always watch unsubscribes and complaints. A version that wins clicks and doubles complaints is not a win.

## Sample size check

The detectable difference depends on the baseline rate and the list size. A rough rule for comparing two rates: to detect an absolute difference `d` between two versions, with `p` the average of the two rates you expect, each group needs very roughly

```text
n per group  ~  16 x p x (1 - p) / d^2
```

This is a common approximation for about 80% power at a two-sided 5% significance level. It is a guide, not an exact calculation; a sample size calculator for two proportions gives a closer figure.

Worked example (hypothetical): baseline click rate 3%. The user hopes to detect a rise to 3.6%, so d = 0.006 and p = (0.03 + 0.036) / 2 = 0.033. n = 16 x 0.033 x 0.967 / 0.000036, about 14,200 per group, so about 28,400 recipients in total. The exact two-proportion formula gives about 13,900 per group, close enough. A list of 4,000 cannot detect that difference in one send.

Two traps that make this worse: comparing three or more versions, or judging several metrics and picking whichever looks best, raises the chance of a false winner. Keep one primary metric and two versions unless the list is very large.

If the list is too small:

- Test bigger changes (a different offer, a different format), which produce bigger differences.
- Repeat the same test over several sends and combine the results.
- Use a goal with a higher base rate if it still fits the question.
- Accept that some choices are judgment calls and skip the test.

## Running it fairly

- Random split by the platform, not "first half of the alphabet" or "old versus new subscribers".
- Both versions sent at the same time, unless send time is the thing tested.
- Do not stop early because one side is ahead after an hour. Early leads often vanish. Wait for the planned window (for example 3 to 7 days for clicks and orders).
- "Winner auto-send" features send a test to a small share, then the "winner" to the rest after a short time. With small test groups and open-based scoring, the pick can be random. If used, set it to clicks and a long enough wait, and know the limits.

## Reading the result

For each version give: recipients, conversions, rate, and the difference with a confidence interval. A simple 95% interval for the difference between two rates is:

```text
SE   = sqrt( pA x (1 - pA) / nA  +  pB x (1 - pB) / nB )
95%  = (pB - pA) +/- 1.96 x SE
```

Worked example (hypothetical): A had 300 clickers out of 10,000 (3.00%), B had 345 out of 10,000 (3.45%). Difference 0.45 points. SE = sqrt(0.03 x 0.97 / 10,000 + 0.0345 x 0.9655 / 10,000), about 0.0025, so the interval is 0.45 +/- 0.49 points, roughly -0.04 to +0.94 points. It includes zero.

If the interval for the difference includes zero, as here, the honest conclusion is "no clear difference at this sample size". Report it that way, even when one number looks bigger. The approximation is fine for counts like these; with very few conversions on either side, use an exact test from a statistics tool instead.

## Keep a test log

One row per test: date, question, versions, sample, primary result with interval, decision, and a note. Over a year this log is worth more than any single test, and it stops the team from rerunning tests they already did.

## Approval

Give the user the written plan and the size check before anything is set up. The agent sends nothing and changes no templates or automations without their clear OK.
