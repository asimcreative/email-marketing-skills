---
name: subject-line-writer
description: Writes and checks email subject lines and preview text that tell the reader what is inside, fit on a phone screen, avoid spam-like patterns, and match the email body, then suggests which options are worth testing. Use when someone asks "write subject lines for this email", "better subject line", "preview text", "preheader", "my open rate is low", "is this subject line spammy", or pastes an email and wants headline options.
license: MIT
---

# Email Subject Line and Preview Text Writer

The inbox shows three things before anyone opens: the sender name, the subject line and the preview text. Together they answer one question for the reader: is this worth my time now? This skill writes those lines so the honest answer is yes. It does not trick people into opening, because opens bought with a misleading subject turn into unsubscribes and spam reports.

## Read the email first

Never write a subject line without the email body. Ask for:

- The full email, or at least the main point and the call to action.
- Who it goes to (whole list, a segment, people who bought before) and what they signed up for.
- The sender name that will show. If the sender name already says "Acme Weekly", the subject does not need to repeat it.
- Past subject lines and their click results if the user has them, to learn what this audience responds to.

## Kinds of subject lines

Write options from several kinds, then pick. Each must be true to the body.

| Kind | Example (hypothetical) | Good for |
| --- | --- | --- |
| Plain statement | Your March invoice is ready | Transactional and service emails |
| Benefit | Cut your packing time with one shelf change | How-to content |
| Specific number | 3 subject lines we stopped using | Lists, when the number is real |
| Question | Still storing orders in a spreadsheet? | When the reader's answer is likely yes |
| Curiosity with substance | The reason your welcome email lands in spam | Newsletters, if the email truly explains it |
| News | New: weekend delivery in Lahore | Announcements |
| Deadline | Workshop seats close Friday | Only when the deadline is real |

## Preview text

The preview text is the line many mail apps show after the subject. If it is not set, the app pulls the first text of the email, which is often "View in browser" or an image alt text.

- Set it on purpose for every email.
- Use it to add, not repeat: the subject names the topic, the preview gives the reason or the detail.
- Some templates need padding characters after the preview text so the app does not pull body text in after it. Check how the user's platform handles this.

Example pair:

```text
Subject: Your welcome email might be the problem
Preview: Three fixes that took one shop from spam folder to inbox
```

## Length and display

- Phones show fewer characters than desktop clients, and the cut-off differs by app and screen. Put the words that matter first, so the line still works if it is cut halfway.
- Read every option on a real phone inbox before choosing.
- Emoji: optional. Some audiences like them, some do not, and they render differently across devices. Never use one to replace a word the meaning depends on.

## Patterns to avoid

- **Misleading lines.** "Re:" or "Fwd:" on a first message, fake order or shipping wording, "Your account" when it is a promotion. Many anti-spam laws ban deceptive subject lines; it also destroys trust.
- **All capitals, many exclamation marks, money symbols in a row.** These look like spam to people, and filters weigh how recipients react.
- **The same subject every time** for a newsletter ("Weekly Update #42"). Readers learn to ignore it. Name the main piece instead.
- **Personalisation that breaks.** "Hi {first_name}" with an empty field shows as "Hi ,". Set a fallback value in the platform.
- **Promises the email does not keep.** If the subject says "5 tips", the email has 5 tips.

Spam filtering today relies much more on sender reputation, authentication and how recipients engage than on single words. A clean subject line cannot rescue a sender with a poor reputation; for that, use the deliverability-troubleshooter skill.

## Choosing and testing

Give the user five to eight options from at least three kinds, with a one-line reason for each. Mark the two you would test against each other.

If the user wants to test:

- Test one difference at a time (benefit versus question, short versus long).
- Judge by clicks or the real goal, not only by opens. Some mail apps open messages automatically for privacy reasons, which inflates open rates and makes small open differences meaningless.
- A tiny list cannot show a reliable winner. See email-ab-test-plan for how big a test needs to be.

## Hand-off

Return the chosen subject, its preview text, one backup pair, and a note on anything in the email body that the subject depends on (a number, a deadline). The user approves the final pair; the agent does not schedule or send the email itself.
