---
name: signup-form-opt-in
description: Plans and reviews email signup forms, where they sit on a site, what they ask, the consent wording, the confirmation step and the first message, so the list grows with people who asked to hear from you. Use when someone asks "how do I grow my email list", "newsletter signup form", "where should my signup form go", "should I use double opt-in", "popup or inline form", "what should the signup form say", "fake signups on my form", or wants a review of an existing opt-in flow.
license: MIT
---

# Email Signup Form and Double Opt-In Flow

A list is only as good as the moment people joined it. This skill designs the path from "I saw a form" to "I am a confirmed subscriber who knows what is coming". It covers placement, fields, wording, consent, confirmation and the first email. The agent drafts and reviews. Any change to a live form or to the sending account happens only after the user says yes.

## Find out first

- What the user sends and how often: weekly newsletter, product updates, offers, a course. The promise on the form must match what actually arrives.
- Who the audience is and where they come from: search, social, a shop checkout, events, partner sites.
- Which countries the subscribers are likely in. Consent rules differ (see the compliance section below), so the form may need different wording.
- The email platform in use and what it supports: single or double opt-in, hidden fields, tags, custom confirmation pages.
- Current numbers if any: visitors to the pages with forms, signups per week, share of signups that confirm. Without these, any change cannot be judged.
- Whether there is an incentive (a guide, a discount, a checklist). If yes, see the lead-magnet-planner skill for the offer itself.

## Placement, from most to least intent

Rank the places by how interested the visitor already is, and put the clearest form where intent is highest.

1. **End of a useful article or tool page.** The reader just got value. An inline form here, tied to the topic, usually converts best per view.
2. **A dedicated signup page.** Needed for links from social profiles, talks and printed material. One goal, no navigation clutter.
3. **Checkout or account creation.** A separate, unticked checkbox for marketing email. Never bundle it with accepting terms.
4. **Header or sidebar.** Low effort, low intent. Fine as a background option.
5. **Popups and slide-ins.** They can add signups and also annoy. If used: delay them (after scroll depth or time on page), do not show them on the first second of a mobile visit, give an obvious close button, and do not show them again to someone who closed one recently. Search engines may treat intrusive mobile interstitials as a poor experience, so check current search guidance before adding a full-screen mobile popup.

## Fields and wording

Ask for the email address only, unless another field clearly earns its place. Each extra field costs signups. A first name helps personalise; a "what are you interested in" choice helps segmentation. Anything else can be asked later in the welcome sequence.

Write the form as a promise, not a request:

```text
Heading:   One practical email-marketing fix, every Tuesday
Line:      Short, plain, no fluff. Unsubscribe in one click.
Field:     Your email
Button:    Send me Tuesday's fix
Below:     We use your email only to send this newsletter. Privacy policy.
```

- The heading says what arrives and how often. "Subscribe to our newsletter" says neither.
- The button says what happens when clicked.
- The line under the button links the privacy policy and states the use plainly.
- If the user also wants to send offers, say so on the form. Surprising people later is the fastest way to spam complaints.

## Single or double opt-in

Double opt-in sends a confirmation link, and the address joins the list only after the click.

| | Single opt-in | Double opt-in |
| --- | --- | --- |
| List size | Grows faster | Grows slower, some never confirm |
| Typos and fake addresses | Get in | Stay out |
| Bots and malicious signups | Get in, can hurt sender reputation | Mostly stay out |
| Proof of consent | Weaker | A timestamped click |

Recommend double opt-in when the form is public and open to bots, when the list feeds offers to regions with strict consent rules, or when deliverability is already shaky. Single opt-in can be reasonable for checkout signups where the address is already verified by the order. Either way, add bot protection to public forms (a hidden honeypot field, rate limits, or a challenge from the platform), because form abuse can sign up real strangers who then report the mail.

## The confirmation page and first email

- The page after submit tells the person exactly what to do next: "Check your inbox for a confirmation email from [sender name]. If it is not there in a few minutes, check spam or promotions."
- The confirmation email is short: one line on what they signed up for, one large confirm button, the sender name they will see from now on.
- After confirming, send the first welcome email straight away, while they remember signing up. The welcome-sequence-writer skill covers what follows.

## Consent records and the law

Rules on marketing consent differ by country and change over time. Some places require clear prior consent for marketing email; others allow sending until the person opts out, with conditions. Ask the user where they and their subscribers are, and tell them to check the current official guidance for those places, or a lawyer for anything unclear. The email-consent-compliance-check skill goes deeper.

Whatever the law, store for each subscriber: the date and time, the form or page they used, the exact wording shown, and the IP address or confirmation click if the platform records it. Without this record, consent is hard to prove.

## Review checklist for an existing form

- [ ] The promise names the content and the frequency.
- [ ] Marketing consent is separate from terms and is not pre-ticked.
- [ ] The privacy policy is linked next to the button.
- [ ] Bot protection is on.
- [ ] Test signup with a fresh address arrives, confirms and tags correctly.
- [ ] The confirmation email lands in the inbox of at least two major mailbox providers, not spam.
- [ ] The form works on a small phone screen and with a keyboard only.
- [ ] Error messages say what is wrong ("That email is missing an @").
- [ ] Confirmation rate is tracked so a drop gets noticed.

## Before changing anything live

Show the user the proposed form text, placement and opt-in setting side by side with the current version. Get their OK before editing the live site or the platform settings, and run a test signup right after the change.
