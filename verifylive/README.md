# VerifyLive plugin

VerifyLive protects online stores from fraud and fake reviews. This plugin brings VerifyLive into your AI assistant. Merchants can check what needs their attention, their plan and usage, VerifyLive's result for one order, and verified reviews. Stores that don't use VerifyLive yet can compare plans and get started.

## Install

```
/plugin marketplace add VerifyLive741/verifylive-plugin
/plugin install verifylive@verifylive
```

## What's inside

**Connector:** the VerifyLive connector at `https://api.verifylive.net/api/v1/mcp-client`. Merchant tools need sign-in with your Shopify store, an email code or your API key.

| Tool | What it does |
|---|---|
| `vlive_needs_attention` | Orders held or stopped, this month's usage, and open items. Read-only. |
| `vlive_plan_status` | Your plan and its included orders. Read-only. |
| `vlive_capabilities` | What your plan includes. Read-only. |
| `vlive_seller_connection` | Whether a Stripe or Square account is connected. Read-only. |
| `vlive_order_decision` | VerifyLive's result for one order, with reasons. Read-only. |
| `vlive_verify_review` | Checks a review against a real purchase and records a proof. |
| `vlive_review_proof` | Looks up a review proof. Read-only. |
| `vlive_review_usage` | This month's review proofs. Read-only. |
| `vlive_help`, `vlive_route` | Product help, and which tool answers a question. Read-only. |

**Skills:** get-started, connect-and-sign-in, needs-attention, plan-and-usage, order-lookup and verified-reviews.

## Try it

- "What needs my attention in VerifyLive this week?"
- "Why was order 1042 held?"
- "What plan am I on, and how much have I used?"
- "Did the person who reviewed product 88 actually buy it? Order 5531, customer 7120."
- "I run a Square store. What would VerifyLive cost and how do I start?"

## What it sends, and where

Everything goes only to `https://api.verifylive.net`, run by VerifyLive LLC. The plugin has no hooks or scripts and runs nothing on your computer. VerifyLive receives only what the assistant sends to these tools, never your conversation. The connector reads only your own store's data. It cannot change an order, respond to a dispute or move money.

Privacy: https://verifylive.net/privacy · Terms: https://verifylive.net/terms · Help: https://verifylive.net/ai-connector · Support: support@verifylive.net
