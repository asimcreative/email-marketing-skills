---
name: deliverability-troubleshooter
description: Finds out why marketing email is landing in spam, being blocked or bouncing, by checking authentication, sender reputation, complaint and bounce rates, list sources, sending patterns and content, then builds a recovery plan. Use when someone says "why are my emails going to spam", "my emails go to junk", "open rate suddenly dropped", "emails not delivered to Gmail or Outlook", "high bounce rate", "blocked by a mailbox provider", "bad sender reputation", "deliverability problem", or is about to restart sending after a long pause.
license: MIT
---

# Email Deliverability Troubleshooter: Why Emails Go to Spam

Deliverability is whether mail reaches the inbox, not only whether the sending platform says "delivered". A message can be accepted by the receiving server and still go to spam. Mailbox providers decide mostly from the sender's reputation, authentication and how recipients react. This skill works through the causes from most to least common and turns the findings into a plan. The agent diagnoses and recommends; pausing campaigns, removing contacts or changing DNS needs the user's OK.

## Pin down the symptom

Ask precise questions before guessing:

- **What changed, and when?** A date helps match the drop with an event: a new list import, a new platform, a DNS change, a jump in volume, a new template.
- **Which providers?** Spam at one provider and inbox at others points to that provider's view of the sender. Problems everywhere point to authentication, the list or the platform.
- **What does the user see?** Lower opens and clicks, bounce messages (ask for the exact bounce text), complaints in the platform, replies saying "this went to spam".
- **Which mail?** Only marketing, or also receipts and staff mail on the same domain?

Get the platform's numbers for the last few campaigns: sent, delivered, hard and soft bounces, complaints, unsubscribes, clicks. A falling open rate alone is a weak signal, because privacy features in some mail apps change how opens are counted.

## Check in this order

### 1. Authentication

Read the headers of a test message received at a major provider. SPF, DKIM and DMARC should show pass, with DKIM signed by the user's domain. Any fail goes to the sender-authentication-setup skill first. Nothing else matters much until this is right.

### 2. Bounce text

Bounce messages often say why. Group them:

- Mailbox does not exist: a list quality problem. Remove these addresses.
- Mailbox full or temporary failure: usually retry; remove if it repeats over several sends.
- Blocked, policy or reputation wording: the receiving provider is refusing the sender. Look up the code in that provider's sender help pages.
- Listed on a blocklist: check the named list, fix the cause, then follow that list's removal process.

### 3. Complaints and reputation

- Look at the complaint rate per campaign. Large providers publish a spam complaint threshold for bulk senders in their sender guidelines; ask the user to read the current number there.
- Use the reputation and postmaster tools the major providers offer for senders who register their domain. They show domain reputation, spam rate and authentication results as the provider sees them.
- Check whether the domain or sending IP is on a public blocklist.

### 4. List source and age

This is the most common root cause.

- Was any list bought, rented, scraped or copied from another business? Those addresses never asked to hear from the user, and they often include spam traps. Stop sending to them.
- Was an old list imported after months or years of no contact? Many addresses will be dead or recycled.
- Does a public form lack bot protection? Fake signups can flood a list.
- How many recipients have not opened or clicked anything in many months? Long-unengaged addresses drag reputation down. See list-hygiene-sunset-policy.

### 5. Sending pattern

- Sudden volume jumps (from a few hundred to tens of thousands) look like a compromised account. Increase slowly.
- A new domain, subdomain or dedicated IP has no reputation yet and needs a gradual warm-up, starting with the most engaged subscribers.
- Irregular bursts after long silences hurt more than a steady rhythm.

### 6. Content and template

Content matters less than reputation, but check: link shorteners from public services, links to domains with a poor reputation, a heavy image with little text, broken HTML, missing plain-text part, a missing or hidden unsubscribe link, a subject line that misleads. Make sure the one-click unsubscribe header is present if the platform supports it.

## Recovery plan

Write the plan as numbered steps with an owner and a date. A typical order:

1. Fix authentication failures.
2. Stop sending to any purchased, scraped or very old imported lists.
3. Remove hard bounces and repeat soft bounces.
4. For the next few weeks, send only to recently engaged subscribers (opened, clicked or bought recently, using a window the user picks). Smaller sends to engaged people rebuild reputation.
5. Grow volume back gradually while watching complaints and bounces per send.
6. Run a re-engagement campaign for the middle group, then suppress those who do not respond.
7. Fix the source: double opt-in, bot protection, clearer signup promise.

Do not promise a recovery time. Reputation recovers at the pace providers decide, and it depends on behaviour over many sends.

## Seed tests, used with care

A promotions tab or folder is not spam. Mail filed there was delivered to the inbox area the provider uses for marketing; do not "fix" it with tricks that hurt trust.

Sending to a set of test inboxes shows where mail lands for those inboxes. It is a hint, not a measure of the whole list, because providers personalise filtering per recipient. Combine it with the provider tools and campaign numbers.

## Report

Give the user: the likely cause or causes ranked by evidence, what the evidence was, the recovery steps, and what to watch after each send. Any action that stops a campaign, deletes or suppresses contacts, or changes DNS is listed as a proposal for them to approve.
