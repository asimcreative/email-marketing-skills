---
name: abandoned-cart-flow
description: Designs the automated reminder emails an online store sends when a known shopper leaves items in the cart or stops at checkout, covering who qualifies, consent, timing, contents, discount rules, exit conditions and how to measure the extra orders it really brings. Use when someone asks "abandoned cart email", "cart recovery emails", "checkout reminder", "browse abandonment", "should I give a discount in cart emails", or runs a store and wants automated flows that sell.
license: MIT
---

# Abandoned Cart Email Flow

Many shoppers add items and leave: they were comparing, got distracted, or hit a surprise at checkout. A cart reminder helps the ones who meant to come back. Done badly, it nags, trains people to wait for a discount, or emails people who never agreed to marketing. This skill sets up a flow that is helpful, lawful and measured honestly. The agent designs and drafts. Switching the flow on, and any discount code, needs the user's OK.

## Who can be emailed

- The store can only email shoppers it knows: logged-in customers, or people who typed their email at checkout.
- Whether a cart reminder counts as marketing, and whether it needs prior consent, depends on the law where the shopper is. In some places it does. Ask the user where their customers are and have them check the official guidance; the email-consent-compliance-check skill helps.
- If consent is required, send reminders only to shoppers who ticked marketing consent, or who meet the lawful basis the user's adviser confirms.
- Never capture an email typed into a field before the shopper submits it unless the store's privacy notice and the local law allow it. When unsure, do not.

## Find out first

- The store platform and email platform, and whether they share cart data (items, images, price, cart link).
- Average order value and the main reasons people leave, if known: shipping cost, delivery time, payment options, account creation. Ask the user to look at checkout analytics. A cart email cannot fix a checkout that surprises people with a high shipping fee at the last step.
- The store's discount policy and margins.
- Whether the user also wants a browse-abandonment flow (viewed products, no cart). It needs the same consent check and should be lighter.

## A default flow to adapt

| # | Timing after the cart was left | Purpose | Contents |
| --- | --- | --- | --- |
| 1 | About 1 hour | Reminder | Item image, name, price, a button back to the same cart, help contact |
| 2 | About 1 day | Remove doubts | Delivery times, returns policy, payment options, real reviews used with permission |
| 3 | About 3 days (optional) | Last nudge | Short reminder; a modest incentive only if the policy allows |

Timings are starting points. Test them for the store's buying cycle; a furniture store and a snack shop differ.

**Exit conditions, checked before every email:**

- The shopper completed the order (on any device or channel the store can see).
- The cart is empty or items are out of stock (or say "back in stock soon" honestly).
- The shopper unsubscribed or withdrew consent.
- The shopper already got this flow recently. Set a limit, for example once per week per person, so frequent browsers are not chased.

## Writing the emails

- The subject line says what it is: "You left something in your cart" is honest and works.
- Show the exact items with images and the current price. If the price changed since the cart was made, show the current price.
- The button must restore the same cart, not the homepage. Test it on phone and desktop, logged in and logged out.
- Give a way to get help (reply, chat, phone). Some shoppers left because of a question.
- No fake urgency: no "only 2 left" unless the stock count is real, no countdowns that reset.
- Include the unsubscribe link and footer details like any marketing email.

## Discount rules

A discount in every first reminder teaches regular customers to abandon carts on purpose. Safer patterns:

- No discount in email 1. Maybe none at all if the margin is thin.
- If email 3 has an incentive, prefer free shipping or a small fixed amount, give it a real expiry, and use single-use codes so they do not spread to coupon sites.
- Exclude customers who received a cart discount recently.

## Measure the extra orders honestly

The platform will report "recovered revenue" for every order placed after a reminder, including people who would have come back anyway.

- If the platform allows, keep a small random holdout group that gets no reminder. Compare the order rate of the holdout with the group that got emails. The difference is the flow's real effect.
- Worked example (hypothetical): over a month, 9,000 eligible carts got the flow and 630 became orders (7%). A random holdout of 1,000 carts got nothing and 50 became orders (5%). The platform reports 630 "recovered" orders, but the extra orders the flow caused are about 9,000 x (7% - 5%) = 180. With a holdout this small the 5% is uncertain, so run it for several months before trusting the gap.
- Report per email: sent, clicks, orders, revenue, unsubscribes and complaints.
- Watch discount cost: revenue from orders that used the cart code, and the margin given away.

## Pre-launch checklist

- [ ] Consent rule confirmed for the store's customer locations.
- [ ] Cart link restores the cart on phone and desktop.
- [ ] Exit conditions tested: place an order after email 1 and confirm email 2 does not send.
- [ ] Prices and images pulled live and correct.
- [ ] Frequency limit per person set.
- [ ] Discount codes single-use with expiry, if used.
- [ ] Holdout group set, if possible.

Show the user every email, the timings, the rules and the test results. The flow is switched on only after they approve it.
