---
name: list-hygiene-sunset-policy
description: Writes and applies a list hygiene routine and a sunset policy, covering hard and soft bounces, role and typo addresses, long-inactive subscribers, when to stop mailing them and how to keep records, so the list stays healthy and the sender keeps a good reputation. Use when someone asks "should I delete inactive subscribers", "clean my email list", "sunset policy", "list hygiene", "my list is big but nobody opens", "remove bounced emails", or pays for contacts who never read.
license: MIT
---

# Email List Cleaning and Sunset Policy

A big list that does not read costs money twice: the platform bills per contact, and silent subscribers teach mailbox providers that the sender's mail is not wanted. Hygiene removes addresses that cannot receive mail. A sunset policy stops mailing people who have stopped engaging, after giving them a fair chance to stay. The agent writes the policy and prepares the lists. Suppressing or deleting contacts happens only after the user reviews the numbers and agrees.

## Facts to collect

- List size and how it splits by signup date.
- Engagement data: last click date for each contact, and last open date (treated with caution).
- Purchase data if connected. A customer who buys every year but never clicks emails is not "inactive" for the business.
- The platform's bounce handling: does it suppress hard bounces automatically? After how many soft bounces?
- How the platform bills (per contact, per send) and whether suppressed contacts still count.
- Any legal or business reason to keep records, such as proof of consent or of an unsubscribe.

## Routine hygiene, every send or every month

- **Hard bounces** (address does not exist, domain does not exist): suppress at once. Most platforms do it automatically; confirm.
- **Soft bounces** (mailbox full, temporary failure): watch. Suppress an address that soft-bounces on several sends in a row. Pick the count with the user.
- **Complaints:** suppress the complainer permanently from marketing mail.
- **Unsubscribes:** honoured fast and kept suppressed forever, including when the list is re-imported or moved to a new platform.
- **Role addresses** (info@, sales@, admin@): often shared mailboxes with higher complaint risk. Keep only if the person signed up with it on purpose.
- **Obvious typos** in the domain (gmial, hotmial): do not silently fix them, since that sends mail to someone who never asked. Suppress, and if possible ask the person to re-subscribe through another channel.

Validation services that check whether an address exists can help before importing an old list. They are not a fix for a list that was collected without consent.

## The sunset policy

Write it down so it runs the same way each time.

```text
Inactive means:   no click in the last N days, AND joined more than N days ago,
                  AND no purchase in the last M days
Step 1 (day 0):   move to "Cooling" segment, send best content only, lower frequency
Step 2:           re-engagement campaign (2 to 3 emails over about two weeks)
Step 3:           no response -> suppress from marketing sends
Step 4:           keep the record (email, consent date, suppression date, reason)
Review:           run monthly; review the N and M values every 6 months
```

Choosing N: it depends on send frequency and buying cycle. A daily sender may call 90 days inactive; a seasonal business with two campaigns a year needs a much longer window. Decide with the user and write the reason in the policy.

Why clicks, not opens: some mail apps load messages automatically for privacy, so a contact can look like an opener without reading. Clicks, replies, purchases and site logins are stronger signals. Use opens only as a weak tie-breaker.

## Suppress or delete

- **Suppress** keeps the contact record but stops sending. Use it by default. It keeps the unsubscribe and consent history and stops an old import from bringing the person back.
- **Delete** removes the record. Use it when the user's privacy policy, a deletion request or a data protection rule requires it. Keep a minimal suppression entry (for example a hashed address) if the platform supports it, so the person is not mailed again by accident. Rules on how long personal data may be kept differ by country; ask the user to check theirs.
- Before any bulk action, export the full list as a dated backup and store it securely.

## Worked example (hypothetical numbers)

A list of 20,000. Last 90 days: 7,000 clicked at least once. Of the other 13,000, 2,500 joined less than 90 days ago (still new) and 1,200 bought something in the last year (in this example no one is in both groups; in real data, count the overlap once). That leaves 13,000 - 2,500 - 1,200 = 9,300 for re-engagement. Say 600 respond. 8,700 are suppressed. The list sent to drops to 20,000 - 8,700 = 11,300, and the share of each send that engages rises, which tends to help inbox placement. The user should see this breakdown before anything is suppressed.

## Check the result

- [ ] Hard bounces, complaints and unsubscribes are suppressed and stay suppressed across imports.
- [ ] The inactive rule protects new subscribers and recent buyers.
- [ ] A re-engagement step happens before any sunset.
- [ ] Backup exported before bulk changes.
- [ ] Policy written with N, M and the review date.

## Ask before acting

Show the user the counts in each group and the exact rule. The agent does not suppress, delete or re-tag contacts until the user confirms, and it applies the first run to a small test group before the full list.
