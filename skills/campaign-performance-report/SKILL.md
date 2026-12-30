---
name: campaign-performance-report
description: Turns raw email campaign numbers into a short report a business owner can act on, with correct rate formulas, the caveats on open and bot-click tracking, revenue and conversion from site analytics, comparisons against the list's own history, and two or three decisions for next time. Use when someone asks "how did my email campaign do", "email marketing report", "email marketing metrics", "what is a good open rate", "click-through rate vs click-to-open", "monthly email report", or pastes a campaign export and wants it explained.
license: MIT
---

# Email Campaign Performance Report

Email platforms show a dashboard full of percentages. A useful report picks the few numbers that answer "did this email do its job, and what do we change next time?" This skill defines each metric so everyone computes it the same way, compares results with the list's own past rather than with internet averages, and ends with decisions. The agent analyses data the user provides; it does not change campaigns or contact data.

## Collect the data

For each campaign in the period:

- Sent, delivered, hard bounces, soft bounces.
- Unique opens (with the caveat below), unique clicks, total clicks per link.
- Unsubscribes and spam complaints.
- Conversions and revenue, ideally from the store or web analytics using the campaign's tracking tags, not only from the email platform's own attribution.
- Segment, send date and time, subject line, main call to action.
- The goal the email had. A newsletter, a sale and a product update are judged differently.

Ask what attribution window the platform uses for revenue (for example "purchases within N days of a click or open"). Opens-based attribution can credit email for sales it did not cause.

## The formulas

Write them in the report so the numbers can be checked.

```text
delivery rate        = delivered / sent
bounce rate          = (hard + soft bounces) / sent
open rate            = unique opens / delivered
click rate (CTR)     = unique clickers / delivered
click-to-open (CTOR) = unique clickers / unique opens
unsubscribe rate     = unsubscribes / delivered
complaint rate       = spam complaints / delivered
conversion rate      = conversions / delivered   (or / unique clickers; say which)
revenue per email    = revenue / delivered
```

Platforms differ in their definitions (some divide by sent, some count total clicks). State which definition each number uses, and keep it the same across reports.

## The open rate caveat

Some mail apps fetch email content, including the tracking pixel, before or without the person reading it, as a privacy feature. This counts as an open. As a result:

- Open rates are inflated and not comparable with years before these features existed.
- Click-to-open is distorted, because the denominator is inflated.
- Subject line tests judged by opens can pick a false winner.

Use clicks, conversions, replies and revenue as the main measures. Report opens as a rough signal and say why. Some platforms try to filter automatic opens; note whether the user's does.

Clicks have a smaller version of the same problem: some corporate security filters open every link in a message to scan it, which records clicks nobody made. Signs are many clicks within seconds of delivery, or every link in one email clicked by the same contact. Ask whether the platform filters bot clicks, and exclude clicks on the unsubscribe link from the click rate.

## Compare with the right baseline

Generic "industry average" open and click rates vary by source, method and year, and are rarely comparable with one list. Compare with:

- The same list's median over the last several campaigns of the same type.
- The same segment last month or last quarter.
- The same campaign type (newsletters with newsletters, promotions with promotions).

Example with hypothetical numbers: this sale email had a click rate of 2.1%. The last six sale emails ranged from 1.6% to 2.4% with a median of 1.9%. That is a normal result, slightly above median, not "great" or "poor".

## Look behind the totals

- **Per link:** which links got clicks. If the footer link to the blog beat the main button, the layout buried the call to action.
- **Per segment:** engaged versus cooling, customers versus non-buyers.
- **Health signals:** complaints and bounces per campaign over time. A rising complaint rate is a warning even when revenue is good. Mailbox providers publish complaint thresholds for bulk senders; ask the user to check the current figures in their guidelines.
- **List growth:** new subscribers minus unsubscribes, bounces and complaints for the period.
- **Small numbers:** with a few hundred recipients, a difference of a few clicks is noise. Say so instead of drawing conclusions.

## Report template

```text
Email report: April (4 campaigns, 9,800 to 10,400 delivered each)

Headline: Clicks steady, sale email drove most revenue, complaints rose on the 18 April send.

Campaign        Delivered  Click rate  Unsub  Complaints  Revenue*
Newsletter 4/04   10,120     3.2%      0.18%    0.02%       -
Sale 4/11         10,310     2.1%      0.31%    0.04%     (from store)
Newsletter 4/18   10,050     2.6%      0.29%    0.08%       -
Product 4/25       9,830     1.4%      0.12%    0.01%     (from store)
*Revenue from store analytics with campaign tags, 7-day click window.

What we learned:
1. ...
Decisions for May:
1. ...
```

All numbers above are placeholders. Keep the headline to one or two sentences and the decisions to two or three, each one specific (who does what, by when).

## Check before sharing

- [ ] Every rate uses the stated formula and the right denominator.
- [ ] Revenue source and attribution window are stated.
- [ ] Opens carry the caveat.
- [ ] Comparisons use the list's own history.
- [ ] Small-sample results are marked as uncertain.
- [ ] Each decision is something the team can actually do.

Share the draft with the user first. If they want it sent to others, they send it or confirm the recipients.
