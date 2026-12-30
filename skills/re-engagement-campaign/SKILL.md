---
name: re-engagement-campaign
description: Plans and writes a short win-back campaign for subscribers who have stopped clicking, with an honest ask to stay, a preference option, a clear last email, and rules for who counts as back and who gets suppressed. Use when someone asks "win back inactive subscribers", "re-engagement email", "do you still want to hear from us email", "wake up my dead list", "last chance email", or is about to restart mailing an old list.
license: MIT
---

# Re-engagement Email Campaign for Inactive Subscribers

People stop reading for ordinary reasons: the content drifted, the frequency was too high, they changed jobs, or the mail began landing in spam. A re-engagement campaign asks inactive subscribers one plain question: do you still want this? Those who say yes, by clicking, stay. Those who stay silent are removed from marketing sends. The goal is a smaller list that reads, not a trick to inflate numbers. The agent plans and writes; the user approves the segment and the send.

## Before writing

- **Who is the target?** Use the inactive definition from list-hygiene-sunset-policy. Exclude new subscribers and recent buyers.
- **Why might they have gone quiet?** Look at when engagement dropped. If it matches a deliverability problem, fix that first with deliverability-troubleshooter, because a win-back email that lands in spam proves nothing.
- **What can the user offer honestly?** Lower frequency, a topic choice, a summary of the best recent content, a real discount if the business wants one.
- **Has the list been mailed recently at all?** A list with no contact for a long time is risky to mail in one go. Send in small batches, starting with the most recently active, and stop if bounces or complaints spike.

## The sequence

Three emails over about two weeks is a common shape. Two can be enough.

| # | Timing | Angle | Call to action |
| --- | --- | --- | --- |
| 1 | Day 0 | "Here is what you missed" with two or three of the best recent pieces | Click any piece, or choose what you want |
| 2 | Day 5 | Ask directly: stay, get less, or leave | Three buttons: Keep me in / Send less / Unsubscribe |
| 3 | Day 12 | Last email, plain and polite: we will stop unless you click | One button: Keep me subscribed |

### Example of email 3 (hypothetical sender)

```text
Subject: Should we stop emailing you?
Preview: One click keeps you on the list. No click, no more emails.

Hi,

It looks like our emails have not been useful to you for a while, so we will stop sending them on 20 May, unless you tell us otherwise.

[Keep me subscribed]

If you would rather go, you do not need to do anything. No hard feelings, and you can always sign up again at example.com/newsletter.

Nadia at Example Studio
```

Do not tell people they "have not opened" anything: open tracking is unreliable, and some of them did read. Keep the tone kind. Guilt trips ("We are so sad you left us") and fake drama tend to cause complaints, which is the opposite of what this campaign needs.

## Rules for who counts as back

Decide before sending:

- **Back:** clicked any link in the campaign (other than unsubscribe), replied, bought, or updated preferences.
- **Not back:** no click. An open alone is weak evidence because some mail apps load messages automatically. If the user wants to count opens, discuss the risk and choose together.
- **Back with less frequency:** chose "send less". Tag them and respect it in planning.

After the last email and a short waiting period, move "not back" contacts to the suppressed group. Do not keep sending "one more last chance".

## Discounts and incentives

A discount can wake buyers, and it can also teach people to go quiet to get one. If the user includes an offer, make it modest, time-limited and the same for everyone in the campaign. Never imply that staying subscribed is required for a refund, warranty or service.

## Measure

- Share of the target group that counts as back.
- Complaint and bounce rates for this campaign compared with normal sends. Higher is common; a big jump means stop and review.
- How the reactivated group engages over the next few regular sends. Some will lapse again.
- Change in engagement rate of normal sends after sunset.

## Approval steps

Show the user the target segment size, the exclusions, the three drafts, the back/not-back rule and the suppression date. Get their OK to send. After the campaign, show the final counts and get a second OK before suppressing anyone.
