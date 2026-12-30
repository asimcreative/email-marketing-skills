---
name: email-consent-compliance-check
description: Reviews an email program against the consent and anti-spam rules that apply where the sender and subscribers are, such as GDPR, CAN-SPAM or CASL, checking how consent was collected and recorded, sender identity, unsubscribe handling, footer details, purchased lists and data requests, and lists what to confirm with a lawyer. Use when someone asks "is my email marketing legal", "do I need consent to email customers", "GDPR email marketing", "CAN-SPAM rules", "can I buy an email list", "what must be in the email footer", "unsubscribe rules", or is starting to email people in a new country.
license: MIT
---

# Email Marketing Consent and Anti-Spam Compliance Check

Anti-spam and privacy laws decide who a business may email, what each email must contain and how fast an unsubscribe must take effect. The rules differ by country, sometimes by state, and they change. This skill does not give legal advice. It runs a structured review, flags gaps, and produces a list of questions for the user to confirm with the official regulator guidance or a lawyer. The agent never decides on its own that a list is safe to mail.

## Establish which rules apply

Ask:

- Where is the business based?
- Where are the subscribers? Rules usually follow the recipient's location, so a small shop can be bound by several countries' rules.
- Who is emailed: consumers, business contacts, or both? Some laws treat them differently.
- What kinds of email are sent: marketing, transactional (receipts, password resets), or a mix? Transactional mail usually has different rules from marketing, but mixing heavy promotion into a receipt can change how it is treated.

Then tell the user which laws are likely relevant and to read the current official guidance from each regulator. Broad patterns, to be checked and not relied on:

- Some places generally require clear prior consent (opt-in) before sending marketing email to individuals, with limited exceptions such as similar products to existing customers.
- Others allow marketing email without prior consent but require accurate sender details, a working opt-out that is honoured promptly, and honest subject lines.
- Privacy laws in many places add rules on how personal data is stored, how long it is kept and how people can ask for it or have it deleted.

Do not quote deadlines, fine amounts or thresholds from memory. If a number matters, find it in the official source and cite it.

## Consent review

For each way people join the list, check:

- [ ] What exactly did the form or checkbox say? Get the wording.
- [ ] Was the marketing consent separate from accepting terms, and unticked by default?
- [ ] Did the wording name the kind of email (newsletter, offers) and who sends it?
- [ ] Is a record kept for each contact: date, source, wording, and confirmation click if double opt-in?
- [ ] Were any contacts added another way: business cards, event lists, a partner's list, an old database, contacts scraped from websites? Each of these needs a separate look and is often not usable for marketing.

**Purchased or rented lists:** in many places, mailing people who never consented to hear from this sender breaks the law, and in every case it harms deliverability. Recommend not using them. If the user already has one, advise not mailing it until a lawyer confirms there is a lawful basis.

## Every marketing email

- [ ] The From name and address truly identify the sender.
- [ ] The subject line is not misleading.
- [ ] A clear, working unsubscribe link, ideally one click, with no login required.
- [ ] One-click unsubscribe headers are present if the mailbox providers the user sends to expect them.
- [ ] The sender's postal address or other identification, where the law requires it.
- [ ] Ads and sponsored content are identifiable as such.

## Unsubscribes and data requests

- [ ] Unsubscribes take effect quickly. Check the deadline in the laws that apply and in mailbox provider rules, and aim well inside it.
- [ ] Unsubscribed addresses are suppressed in every tool that sends marketing, not only the main platform (CRM, store, ad audiences).
- [ ] Suppression survives imports and platform migrations.
- [ ] There is a process for requests to see, correct or delete personal data, with someone responsible.
- [ ] The privacy policy describes the email program accurately.

## Tools and processors

- List every service that holds subscriber data. Ask whether each has a data processing agreement where the law calls for one, and where the data is stored, since some laws restrict transfers abroad.

## Output

Write a short review:

```text
Applies (to confirm): [laws the user should check, with links to the regulators]
OK:                   [what already meets the checklist]
Gaps:                 [each gap, why it matters, a suggested fix]
Ask a lawyer:         [questions that depend on legal interpretation]
Do not mail yet:      [any list or segment with unclear consent]
```

## Ask before acting

The agent recommends; it does not delete contacts, change forms or send any email based on this review without the user's OK. For anything uncertain, the answer is to pause that list and confirm, not to guess.
