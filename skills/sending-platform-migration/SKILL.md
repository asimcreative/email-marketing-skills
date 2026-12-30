---
name: sending-platform-migration
description: Plans a move from one email marketing platform (ESP) to another without losing subscribers, consent history, suppressions, automations or sender reputation, with a field map, a cut-over order, authentication on the new platform and a gradual warm-up. Use when someone says "switching email platforms", "migrate my email list", "move subscribers to a new email tool", "export from one ESP and import to another", "change email service provider", "new sending domain warm-up", or worries about deliverability after changing providers.
license: MIT
---

# Email Marketing Platform Migration

Changing email platforms looks like an export and an import. The real risks are quieter: unsubscribed people imported back as active, automations that silently stop, forms still posting to the old account, and a sudden full-volume send from a platform the mailbox providers have never seen the user send from. This skill plans the move as a project with a checklist and a rollback. The agent plans, maps and checks. Exports, imports, DNS edits, form changes and the first sends happen only with the user's approval at each step.

## Inventory the old platform

List everything that lives there, not only contacts:

- **Contacts:** all statuses (subscribed, unsubscribed, bounced, complained, cleaned, pending confirmation).
- **Fields and tags:** names, types, how many contacts have each.
- **Consent data:** signup date, source, IP or confirmation timestamp, the form wording if stored.
- **Segments:** rules written out, since they rarely export.
- **Automations:** welcome sequence, abandoned cart, birthday, re-engagement, transactional triggers. Copy every email's content, timing and conditions.
- **Forms and landing pages:** where each is embedded on the site.
- **Integrations:** store, CRM, webinar tool, payment system, zaps or webhooks.
- **Templates and assets:** images hosted by the old platform may disappear when the account closes, breaking old emails and archive pages.
- **Reporting history:** export campaign results the user wants to keep.

## Map fields before importing

```text
Old field            New field          Notes
EMAIL                email              key
FNAME                first_name
SIGNUP_SOURCE        source             values renamed: "popup-2023" -> "popup"
OPTIN_TIME           consent_date       keep original date, not import date
MEMBER_RATING        (drop)             old platform's own score, not portable
tag: customer        tag: customer
tag: Customer        tag: customer      merge duplicates
```

- Keep original consent dates. An import date is not proof of consent.
- Clean duplicate tags and empty fields now; migration is the cheapest moment.
- Decide what not to bring: contacts the user has already decided to sunset can stay behind as a suppression list.

## Protect suppressions first

Import unsubscribed, bounced and complained addresses to the new platform's suppression list **before** importing active contacts. Then any later import that contains those addresses will not reactivate them. Check this with a test: import a small file containing one known unsubscribed address and confirm it stays suppressed.

## Order of cut-over

1. Set up the new account, sending domain and authentication (SPF, DKIM, DMARC alignment). See sender-authentication-setup.
2. Import suppressions, then active contacts, then rebuild segments.
3. Rebuild automations, but keep them off. Test each with a test contact.
4. Point forms and integrations to the new platform. Run a test signup through each form.
5. Pause automations on the old platform the moment the new ones go live, so nobody gets two welcome emails.
6. Keep the old account readable for a while (for consent records and reports) if the cost allows, and export everything before closing it.

## Warm-up on the new platform

If the new platform uses a new sending IP, a new domain or subdomain, or the user changes their From domain, mailbox providers will be cautious. Even with the same domain, a sharp change in the sending infrastructure can be noticed.

- Start with the most engaged subscribers (recent clickers and buyers).
- Send smaller batches first and increase gradually over the first weeks, watching bounces and complaints after each send.
- Do not start with a big promotion to the full list.
- If the platform offers a shared IP pool, a warm-up plan or guidance, follow theirs; their pools behave differently from a dedicated IP.

The schedule depends on list size, engagement and the platform. Agree on one with the user and adjust after each send instead of following a fixed table.

## Verification checklist

- [ ] Contact counts per status match between old export and new import (with the planned exclusions explained).
- [ ] A known unsubscribed address cannot be mailed in the new platform.
- [ ] Every form creates a contact with the right tags and consent data.
- [ ] Every automation triggers once, for a test contact, with correct links.
- [ ] Old automations are paused.
- [ ] Authentication passes in real message headers from the new platform.
- [ ] Images in templates are hosted in a place that will not disappear.
- [ ] First sends show normal bounce and complaint rates.
- [ ] After the old account is closed, its SPF include and DKIM records are removed from DNS, so a closed service cannot still send as the domain.

## Rollback

Before cut-over, write down how to switch forms and integrations back, and keep the old account active until the new one has run cleanly for a few sends. Present the whole plan and get the user's OK before the first export, again before the first import, and again before the first send.
