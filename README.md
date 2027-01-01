# Email Marketing Skills: 17 agent skills for email marketing: growing a list people asked to join, reaching the inbox, writing welcome, launch and cart emails, and reading campaign results

**Email Marketing Skills is a free, open-source collection of 17 agent skills for email marketing: signup forms and double opt-in, welcome and launch sequences, abandoned cart emails, newsletters, subject lines, SPF, DKIM and DMARC setup, fixing emails that go to spam, list cleaning, segmentation, A/B tests and campaign reports. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the traps and the checks for one email marketing job. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/email-marketing-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/email-marketing-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/email-marketing-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills explain process, not law. Rules on email consent, anti-spam and personal data differ by country and change over time; check the official guidance where you and your subscribers are, and confirm anything uncertain with a qualified lawyer.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/email-marketing-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/email-marketing-skills --skill deliverability-troubleshooter
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/email-marketing-skills
/plugin install email-marketing-skills@email-marketing-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [abandoned-cart-flow](skills/abandoned-cart-flow/SKILL.md) | Designs the automated reminder emails an online store sends when a known shopper leaves items in the cart or stops at checkout, covering who qualifies, consent, timing, contents, discount rules, exit conditions and how to measure the extra orders it really brings. |
| [campaign-performance-report](skills/campaign-performance-report/SKILL.md) | Turns raw email campaign numbers into a short report a business owner can act on, with correct rate formulas, the caveats on open and bot-click tracking, revenue and conversion from site analytics, comparisons against the list's own history, and two or three decisions for next time. |
| [deliverability-troubleshooter](skills/deliverability-troubleshooter/SKILL.md) | Finds out why marketing email is landing in spam, being blocked or bouncing, by checking authentication, sender reputation, complaint and bounce rates, list sources, sending patterns and content, then builds a recovery plan. |
| [email-ab-test-plan](skills/email-ab-test-plan/SKILL.md) | Plans an email A/B test that can actually produce an answer, with one change, a metric tied to the goal, a sample size check, a fixed decision rule written in advance, and a log of results, and explains when a list is too small to test. |
| [email-consent-compliance-check](skills/email-consent-compliance-check/SKILL.md) | Reviews an email program against the consent and anti-spam rules that apply where the sender and subscribers are, such as GDPR, CAN-SPAM or CASL, checking how consent was collected and recorded, sender identity, unsubscribe handling, footer details, purchased lists and data requests, and lists what to confirm with a lawyer. |
| [launch-email-sequence](skills/launch-email-sequence/SKILL.md) | Plans the emails around a product, course or service launch or a time-limited sale, from early interest and waitlist, through the open, the reminders and the honest close, with segments to include and exclude, frequency limits and a plan for the days after. |
| [lead-magnet-planner](skills/lead-magnet-planner/SKILL.md) | Chooses and outlines a free offer that people trade their email for, such as a checklist, template, mini course or calculator, matched to what the list later sells or sends, and plans its delivery and follow-up. |
| [list-hygiene-sunset-policy](skills/list-hygiene-sunset-policy/SKILL.md) | Writes and applies a list hygiene routine and a sunset policy, covering hard and soft bounces, role and typo addresses, long-inactive subscribers, when to stop mailing them and how to keep records, so the list stays healthy and the sender keeps a good reputation. |
| [list-segmentation-plan](skills/list-segmentation-plan/SKILL.md) | Designs a small set of useful segments for an email list from signup source, stated interests, engagement and purchase history, defines each one so it can be built in the platform, and plans what each group gets. |
| [newsletter-issue-planner](skills/newsletter-issue-planner/SKILL.md) | Plans and assembles one newsletter issue, from picking the lead story and sections to writing the intro, ordering links, placing a sponsor or offer, and the final read before scheduling, while keeping a steady format readers recognise. |
| [pre-send-qa-checklist](skills/pre-send-qa-checklist/SKILL.md) | Runs a final quality check on a marketing email before it is scheduled, covering audience and suppression, sender details, links and tracking, personalisation fallbacks, rendering on phones and dark mode, images and alt text, plain-text version, footer and a test send. |
| [re-engagement-campaign](skills/re-engagement-campaign/SKILL.md) | Plans and writes a short win-back campaign for subscribers who have stopped clicking, with an honest ask to stay, a preference option, a clear last email, and rules for who counts as back and who gets suppressed. |
| [sender-authentication-setup](skills/sender-authentication-setup/SKILL.md) | Sets up and checks SPF, DKIM and DMARC for a domain that sends marketing email, including multiple senders, the SPF 10-lookup limit, alignment, a custom bounce domain, a staged DMARC policy from none to reject, and reading aggregate reports. |
| [sending-platform-migration](skills/sending-platform-migration/SKILL.md) | Plans a move from one email marketing platform (ESP) to another without losing subscribers, consent history, suppressions, automations or sender reputation, with a field map, a cut-over order, authentication on the new platform and a gradual warm-up. |
| [signup-form-opt-in](skills/signup-form-opt-in/SKILL.md) | Plans and reviews email signup forms, where they sit on a site, what they ask, the consent wording, the confirmation step and the first message, so the list grows with people who asked to hear from you. |
| [subject-line-writer](skills/subject-line-writer/SKILL.md) | Writes and checks email subject lines and preview text that tell the reader what is inside, fit on a phone screen, avoid spam-like patterns, and match the email body, then suggests which options are worth testing. |
| [welcome-sequence-writer](skills/welcome-sequence-writer/SKILL.md) | Plans and drafts the automated emails a new subscriber gets in their first days, from the instant welcome to the first gentle offer, with timing, goals per email, subject lines and exit rules. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My emails have started going to spam. | [deliverability-troubleshooter](skills/deliverability-troubleshooter/SKILL.md) |
| People sign up and then never open anything I send. | [welcome-sequence-writer](skills/welcome-sequence-writer/SKILL.md) |
| My email tool says my domain is not authenticated. | [sender-authentication-setup](skills/sender-authentication-setup/SKILL.md) |
| Half my list has not clicked in a year. Should I delete them? | [list-hygiene-sunset-policy](skills/list-hygiene-sunset-policy/SKILL.md) |
| I have the campaign numbers but don't know if it went well. | [campaign-performance-report](skills/campaign-performance-report/SKILL.md) |
| I'm about to send to the whole list and want to be sure nothing is broken. | [pre-send-qa-checklist](skills/pre-send-qa-checklist/SKILL.md) |

## Who it is for

For small business owners, creators, newsletter writers and marketers who run their own email program, and for anyone who wants an agent to plan and check the work instead of guessing. You get skills that build a list from real consent, write welcome and launch sequences, set up SPF, DKIM and DMARC, find out why mail lands in spam, clean out inactive subscribers fairly, test changes with enough data to mean something and report results against your own history. The skills never send, schedule or delete anything without your OK, and they point you to official sources and a lawyer where consent and anti-spam law matter.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the deliverability-troubleshooter skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### Why are my marketing emails going to spam?

The usual causes are missing or failing SPF, DKIM and DMARC, a list with old, bought or unconfirmed addresses, high complaint or bounce rates, and sudden jumps in volume. Mailbox providers judge mostly by sender reputation and how recipients react, so fixing the list and authentication matters more than changing words in the subject line.

### What is a good email open rate?

There is no single good number, because published averages differ by source, industry and year, and privacy features in some mail apps now count automatic opens. Compare each campaign with your own list's recent results for the same type of email, and judge success mainly by clicks, replies and sales.

### Should I use single or double opt-in?

Double opt-in grows the list more slowly but keeps out typos, fake addresses and bot signups, and it gives a timestamped record of consent. It is the safer choice for public forms and for lists that include people in places with strict consent rules.

### Do I need SPF, DKIM and DMARC to send newsletters?

In practice, yes. Large mailbox providers publish requirements for bulk senders that include authentication and a DMARC record, and unauthenticated mail is more likely to be filtered. Check each provider's current sender guidelines, since the details change.

### Should I delete inactive email subscribers?

Usually you suppress them rather than delete them, after a short re-engagement campaign gives them a chance to stay. Mailing people who never engage hurts inbox placement, while a suppression record stops them being imported back by mistake. Delete records when a deletion request or your data rules require it.

### Can I buy an email list for marketing?

It is a bad idea. In many countries, marketing email to people who never agreed to hear from you breaks anti-spam or privacy law, and bought lists often contain dead addresses and spam traps that damage your sender reputation. Grow the list through your own signup forms instead.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/email-marketing-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
