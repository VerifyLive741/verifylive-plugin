---
name: plan-and-usage
description: Answer a VerifyLive merchant's questions about their plan, what it includes, how much of it they've used this month, and whether their Stripe or Square account is connected. Use for "what plan am I on", "how many orders have I used", or "is my store connected".
---

# Plan and usage

- **Plan:** call `vlive_plan_status`. `included` is the plan's included orders. `lastScoredOrders` is a plan limit, not a count of orders already scored. When `billedBy` is `shopify`, billing and the trial are handled in Shopify.
- **Usage this month:** call `vlive_needs_attention` and use `ordersScoredThisMonth` and `includedUsedPercent`.
- **What the plan includes:** call `vlive_capabilities`.
- **Stripe or Square connection:** call `vlive_seller_connection`. Shopify stores connect through the Shopify app, so "not connected" for Stripe and Square is normal for them.
- **How something works:** call `vlive_help` with a topic, or with no topic to list the topics.

Never quote a plan, price or limit from memory. To change plans, Shopify merchants use the VerifyLive app in Shopify admin. Others see https://verifylive.net/pricing.
