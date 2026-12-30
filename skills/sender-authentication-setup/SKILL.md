---
name: sender-authentication-setup
description: Sets up and checks SPF, DKIM and DMARC for a domain that sends marketing email, including multiple senders, the SPF 10-lookup limit, alignment, a custom bounce domain, a staged DMARC policy from none to reject, and reading aggregate reports. Use when someone asks "how do I set up SPF DKIM DMARC", "my email platform says domain not authenticated", "DMARC record example", "SPF too many DNS lookups", "emails failing authentication", "bulk sender requirements for Gmail and Yahoo", or "should I move DMARC to reject".
license: MIT
---

# SPF, DKIM and DMARC Setup for Email Senders

Mailbox providers need proof that mail claiming to come from a domain was really sent with the owner's permission. SPF, DKIM and DMARC give that proof through DNS records. Large mailbox providers now expect them from bulk senders, and mail without them is more likely to be filtered or rejected. This skill plans the records, checks them and moves DMARC to enforcement safely. DNS changes can break all mail for a domain, so the agent prepares records and the user (or their DNS admin) applies them after review.

## Inventory every sender first

The common failure is authenticating the marketing platform and forgetting everything else. List every service that sends mail with the domain in the From address:

- The mailbox provider for staff mail.
- The email marketing platform.
- The online store, booking system, helpdesk, invoicing tool, CRM.
- Website contact forms and the web server itself.
- Any agency or partner sending on the user's behalf.

For each, note the setup instructions the service publishes (its SPF include value, its DKIM records). Use the vendor's current documentation, not remembered values.

Consider sending marketing mail from a subdomain (for example `news.example.com`). It keeps marketing reputation separate from staff mail and makes records easier to manage. Ask the user before deciding; it changes the From address readers see.

## SPF

SPF lists who may send for the domain, in one TXT record.

```text
example.com.  TXT  "v=spf1 include:_spf.mailhost.example include:send.platform.example -all"
```

- Only one SPF record per domain or subdomain. Two records means SPF fails. Merge them.
- SPF allows at most 10 DNS lookups while evaluating. Each `include`, `a`, `mx`, `ptr`, `exists` and `redirect` counts, including the lookups inside included records; `ip4` and `ip6` do not. Too many lookups gives a permanent error, which receivers treat as a fail. Lookups that return nothing also count against a small separate limit, so remove includes for services no longer used. Avoid `ptr`, which the SPF standard discourages. Check the result with an SPF lookup tool.
- End with `~all` (soft fail) while setting up, then `-all` once every sender is listed, if the user is confident in the inventory.
- SPF checks the envelope sender (the bounce address, also called Return-Path), which many platforms set to their own domain. Then SPF can pass but not align with the From domain. Some platforms let the user set a custom bounce domain (for example `bounce.example.com`) so SPF aligns too; otherwise DKIM is what carries DMARC alignment.

## DKIM

DKIM signs each message with a private key; the public key sits in DNS under a selector.

- Turn on DKIM signing with the user's own domain in each sending service. Most give one or more CNAME or TXT records to add.
- Use the key length the service recommends; 2048-bit keys are widely recommended where supported.
- Each service gets its own selector, so they do not clash.
- After adding records, send a test and read the message headers: look for `dkim=pass` with `header.d=` set to the user's domain (or a subdomain of it), not the platform's domain.

## DMARC

DMARC tells receivers what to do when a message fails, and asks them to send reports. It passes only if SPF or DKIM passes **and** the domain that passed aligns with the From domain. Alignment is relaxed by default: `news.example.com` aligns with `example.com` because they share the same organisational domain. Strict alignment (`adkim=s`, `aspf=s`) needs an exact match; leave the default unless there is a reason.

Start in monitoring mode:

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

Then tighten in stages, moving on only when reports show every real sender passing:

| Stage | Policy | Meaning |
| --- | --- | --- |
| 1 | `p=none` | Monitor only. Collect reports for a few weeks. |
| 2 | `p=quarantine; pct=25` and upward | Some failing mail goes to spam. |
| 3 | `p=quarantine` | All failing mail goes to spam. |
| 4 | `p=reject` | Failing mail is refused. Strongest protection against spoofing. |

- The `pct` tag for partial rollout is being replaced in the updated DMARC standard, and receivers treat it differently. If the user wants a partial step, check how their main providers handle it; otherwise move from `none` to `quarantine` once reports are clean.
- Subdomains follow the main domain's policy unless an `sp=` tag sets their own. If marketing sends from a subdomain with its own DMARC record, that record applies to it. Check both when reading reports.
- Aggregate reports (`rua`) arrive as XML files. A DMARC report reader or service turns them into a list of sending sources, volumes and pass rates.
- Before each step, every legitimate source in the reports must pass with alignment. A source the user does not recognise may be a forgotten tool or someone spoofing the domain; find out which before enforcing.
- If the reports mailbox is on another domain, that domain needs an authorisation record. Many report services explain this.

## Mailbox provider requirements

Large providers publish requirements for bulk senders, covering authentication, DMARC, one-click unsubscribe and low spam complaint rates. These rules change. Ask the user which providers dominate their list and have them read the current sender guidelines for each, rather than relying on numbers remembered from an older version.

## Check the result

- [ ] One SPF record per sending domain, under 10 lookups, every sender included.
- [ ] DKIM passes and aligns for each sending service (check real headers, not only the platform's green tick).
- [ ] DMARC record exists, reports arrive and are read.
- [ ] Test mail to the main providers shows SPF, DKIM and DMARC as pass in the headers.
- [ ] A plan and dates exist for moving DMARC towards enforcement.
- [ ] Unused services are removed from SPF and their DKIM keys deleted.

## Before changing DNS

Show the user the exact records to add, change or remove, the current records they replace, and what could break. Changes take effect as DNS caches expire (each record has a TTL), so plan them at a quiet time, and lower the TTL a day ahead if quick rollback may be needed. Keep a copy of the old values so the change can be undone. The agent never edits DNS itself without the user's clear OK, and never moves DMARC to quarantine or reject without reviewing the reports with them first.
