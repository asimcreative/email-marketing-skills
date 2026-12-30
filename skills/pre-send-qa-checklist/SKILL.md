---
name: pre-send-qa-checklist
description: Runs a final quality check on a marketing email before it is scheduled, covering audience and suppression, sender details, links and tracking, personalisation fallbacks, rendering on phones and dark mode, images and alt text, plain-text version, footer and a test send. Use when someone says "check this email before I send", "pre-send checklist", "QA my campaign", "did I miss anything", "test email looks broken", or is about to send to a large or important list.
license: MIT
---

# Email Pre-Send QA Checklist

Once a campaign is sent it cannot be taken back. Every mistake reaches every inbox at once: a wrong segment, a broken link, "Hi {name}", a price that ended yesterday. This skill walks through the checks in the order that catches the costliest errors first. The agent checks and reports. It does not press send; the user does, after the agent's report is clean or the user accepts the open items.

## What to ask for

- The campaign in the platform (a preview link or the exported HTML and plain text).
- The audience: which list or segment, which suppression lists, the expected recipient count.
- The planned send time and time zone.
- The goal and the one call to action.
- Anything time-sensitive in the email: prices, dates, codes, stock.

## 1. Audience: the most expensive mistakes

- [ ] The segment is the intended one. Compare the recipient count with what the user expects. A count far higher or lower than expected is a stop sign.
- [ ] Unsubscribed, bounced and complained addresses are excluded. Most platforms do this automatically; confirm it for imported lists.
- [ ] Suppression lists are applied: recent buyers for a sales email, customers in a support dispute, staff and test addresses if not wanted.
- [ ] People in an active automation (for example the welcome sequence) are excluded if the user wants that.
- [ ] Every recipient gave the consent this kind of email needs (see email-consent-compliance-check).

## 2. Sender and envelope

- [ ] Sender name is the one readers know.
- [ ] From address uses the user's own authenticated domain, not a free mailbox domain.
- [ ] Reply-to goes to a monitored inbox, not "noreply", unless the user has a reason.
- [ ] Subject and preview text are final and match the body.

## 3. Content facts

- [ ] Prices, dates, times (with time zone) and codes are correct and still valid at send time.
- [ ] Discount codes work: test one in the real checkout.
- [ ] Claims are true and can be backed up. Testimonials are real and used with permission.
- [ ] Names of products, people and places are spelled right.
- [ ] Ads or sponsored parts are labelled.

## 4. Links and tracking

- [ ] Click every link in the test send, including the logo, images, buttons and footer.
- [ ] Each link goes to the right page, and the page works on a phone.
- [ ] Tracking parameters (for example UTM tags) follow the user's naming rule and are the same for every link in the campaign.
- [ ] No link points to a staging site, an admin page or a draft.
- [ ] The unsubscribe link works and removes the test address.
- [ ] If the platform adds a one-click unsubscribe header, it is on.

## 5. Personalisation and dynamic content

- [ ] Every merge field has a fallback ("Hi there" if first name is empty).
- [ ] Preview the email as at least three real contacts: one with full data, one with empty fields, one in each content variant.
- [ ] Conditional blocks show to the right people.

## 6. Rendering

- [ ] Read the test on a phone, a desktop app and a webmail client, in the providers most of the list uses.
- [ ] Check dark mode: logos with transparent backgrounds, dark text on images, buttons that lose contrast.
- [ ] Check with images turned off: the message and call to action still make sense, and every image has alt text that says what it shows or does.
- [ ] Text is large enough to read on a phone and buttons are big enough to tap.
- [ ] Colour contrast between text and background is readable.
- [ ] Very long emails may be clipped by some providers. Keep the key content and the call to action near the top.

## 7. Plain-text version and footer

- [ ] The plain-text part exists and reads properly (not a jumble of image names and tracking links).
- [ ] The footer has the unsubscribe link, the reason the person gets this email, and the postal address if the user's law requires it.
- [ ] The privacy policy link works.

## 8. The test send

Send to a small seed group: the user, a colleague, and test inboxes at the main providers. Check that it lands in the inbox, not spam or a promotions tab the user did not expect. A sudden move to spam points to a reputation or authentication problem; pause and use deliverability-troubleshooter.

## Report format

```text
Campaign: Spring sale, segment "Bought in last 12 months" (expected ~4,200)
Blocking:  Discount code SPRING20 returns "invalid" in checkout
Blocking:  Footer missing postal address
Fix soon:  Hero image has no alt text
Checked:   Audience count 4,187, suppressions on, links 14/14 OK, dark mode OK
```

Blocking items must be fixed before sending. Give the user the report and wait for their decision. Scheduling or sending is done only on their explicit instruction.
