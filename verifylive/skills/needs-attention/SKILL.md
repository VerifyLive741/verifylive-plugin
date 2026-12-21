---
name: needs-attention
description: Check whether anything in VerifyLive needs the merchant's attention (orders held for review or stopped, plan usage, open disputes, review proofs). Use for "what needs my attention", a daily or weekly store check-in, or "anything flagged?".
---

# What needs my attention

1. Call `vlive_needs_attention`. Pass `hours` (1 to 168) when they name a window, for example 168 for "this week". The default is 24.
2. Lead with the tool's `summary`, in plain words.
3. If orders were held for review or stopped, list each with its order id, amount and when it was scored. Offer to explain one with the order-lookup skill.
4. Mention plan usage only if it's notable: close to or past the included orders, or the plan isn't active.
5. If `needsAttention` is false, say so in one line and stop.

For a scheduled check-in, keep it to two or three lines unless something needs action.

## Don't

- Don't invent orders, counts or trends the tool didn't return.
- The connector cannot change orders. To act on an order, the merchant uses their store's admin (Shopify, Stripe or Square).
