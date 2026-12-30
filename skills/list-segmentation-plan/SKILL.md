---
name: list-segmentation-plan
description: Designs a small set of useful segments for an email list from signup source, stated interests, engagement and purchase history, defines each one so it can be built in the platform, and plans what each group gets. Use when someone asks "how should I segment my email list", "send different emails to different people", "tags vs lists", "who should get this campaign", "my list is one big blast", or wants to target buyers, new subscribers or inactive readers separately.
license: MIT
---

# Email List Segmentation Plan

Sending everything to everyone is simple, and it is the reason many lists slowly stop reading. Segmentation means choosing groups whose needs differ enough to deserve different emails. This skill builds a short, maintainable segment plan, not a maze of fifty tags nobody understands. The agent designs segments and rules; creating, merging or deleting segments and tags in the platform happens only after the user approves.

## Learn what data exists

Ask the user to list, or export a sample of, the fields and tags they already have. Typically:

- **Signup data:** date joined, form or lead magnet, landing page, country if collected.
- **Stated preferences:** topics chosen, frequency chosen.
- **Engagement:** last click date, last open date (less reliable), number of clicks in a period.
- **Purchase data** (if a store or CRM is connected): first and last order date, number of orders, products or categories bought, total spent.
- **Lifecycle:** trial, customer, cancelled, lead, partner.

Check the quality: how many contacts have each field filled, whether old imports lack data, whether tags have duplicates such as "Customer" and "customers".

## Start with the segments that change what you send

A segment is worth having only if some email goes to it and not to others. Begin with a few that almost every list benefits from:

| Segment | Rule (example) | What changes for them |
| --- | --- | --- |
| New subscribers | Joined in the last 30 days | Welcome sequence; held out of heavy promotions |
| Engaged | Clicked in the last 90 days | Gets everything; first in line for warm-up and launches |
| Cooling | No click in 90 to 180 days | Fewer sends, best content only |
| Inactive | No click in 180+ days and joined more than 180 days ago | Re-engagement, then sunset |
| Customers | At least one order | No "first order" discounts; product care and cross-sell |
| Non-buyers | Subscribed, no order | Education, proof, a first offer |
| Interest A / B | Chose topic A or B, or clicked A or B links | Topic-specific content |

The day counts are placeholders. Pick windows that fit how often the user sends and how often people buy. A weekly newsletter and a twice-a-year product launch need very different windows.

## Define each segment precisely

Write every segment as a rule the platform can run, so anyone can rebuild it:

```text
Name:        Customers - repeat
Rule:        orders_count >= 2 AND unsubscribed = false
Updates:     automatically (dynamic segment)
Used for:    early access emails, loyalty offers
Excluded:    contacts with an open support complaint (tag: support-open)
Owner:       Nadia
```

- Prefer dynamic segments that update themselves over static lists that go stale.
- Keep tags for facts (bought-course-x, signup-webinar-may) and segments for rules built on those facts.
- Give names that say what the group is. "Seg 4 final" will not be understood in six months.

## Learn interests without asking too much

- Ask one interest question in the welcome sequence with one-click links that set a tag.
- Tag clicks on topic-specific links in regular sends.
- Offer a preference page where people pick topics and frequency. Many people who would unsubscribe choose "less often" instead when offered.

## Traps

- **Too many segments.** Every segment needs content. If the user cannot write different emails for a group, merge it.
- **Groups too small to judge.** A segment of a few dozen people cannot show reliable results per campaign. Combine them for reporting.
- **Sensitive data.** Do not segment by health, religion, political views, sexuality or similar sensitive traits unless the user has a lawful basis and explicit consent where the law requires it. Rules on sensitive data are strict in many countries; tell the user to check before using it.
- **Contradictions.** A person can be in "Inactive" and in "Customers". Decide which rule wins for each campaign, usually through exclusions.
- **Frequency overload.** Segments multiply sends. Set a cap on how many marketing emails one person can get in a week, and check it when planning campaigns.

## Check the plan

- [ ] Each segment has a rule, an owner and at least one email type that uses it.
- [ ] Segment sizes are counted, and nothing important is empty because of missing data.
- [ ] Exclusions are listed for each campaign type.
- [ ] A weekly send cap per person exists.
- [ ] Reporting groups are big enough to compare.

## Hand-off

Give the user the segment table, the rule for each, the cleanup list for existing tags, and the order to build them in. Building, renaming or deleting segments and tags in the live platform waits for their OK, and deletions should be preceded by an export as a backup.
