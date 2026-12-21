---
name: order-lookup
description: Look up VerifyLive's result for one order (Keep, Review or Stop, risk level and reasons). Use when a merchant asks why an order was held or stopped, or what VerifyLive said about an order.
---

# One order

1. Ask for the order id if they didn't give it. Pass the id only: no customer names, emails or addresses.
2. Call `vlive_order_decision` with `orderId`.
3. Give the decision, the risk level, the amount and the reasons, in the tool's words.
4. If the order isn't in VerifyLive history, say so. It may be older, or from a store not connected to VerifyLive.
5. A signal-only account gets a risk level and reasons with no decision. Don't add one.

The connector cannot change an order, cancel it, refund it or respond to a dispute. The merchant does that in their store's admin.

Don't speculate about how the score was computed beyond the reasons returned.
