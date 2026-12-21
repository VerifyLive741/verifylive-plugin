---
name: get-started
description: Help a store owner who doesn't use VerifyLive yet understand what it does, compare plans, check their storefront, and sign up on Shopify, Stripe, Square or another platform. Use when someone asks what VerifyLive is, what it costs, whether it fits their store, or how to start.
---

# Get started with VerifyLive

VerifyLive protects online stores from fraud and fake reviews. It scores each order (Keep, Review or Stop), builds the chargeback evidence package on plans that include it (the merchant reviews and submits it), and proves a review came from a real buyer. It works with Shopify, Stripe and Square.

## 1. Find out about the store

Ask in one short message: where the store takes payments (Shopify, Stripe, Square or something else), and roughly how many orders a month. Don't ask for order data, customer data or keys.

## 2. Plans and prices

- If the `vlive_plans_and_pricing` tool is available, call it and quote only what it returns.
- If it isn't, send them to https://verifylive.net/pricing.
- Never quote a price, trial length or plan feature from memory or from this file.
- Recommend one plan in a sentence, based on their monthly orders and whether they want chargeback evidence packages or verified reviews.
- Plans are a flat monthly price plus a per-order price after the included orders. They are never a percent of sales.

## 3. Optional: storefront check

If the `vlive_storefront_readiness_check` tool is available and they give their store's public domain, run it. Present the result as a quick public scan, not full fraud coverage.

## 4. Sign up

- If the `vlive_get_started` tool is available, call it with their platform and give the steps it returns.
- Otherwise:
  - **Shopify:** install from the Shopify App Store at https://apps.shopify.com/verifylive and choose a plan in the app.
  - **Stripe or Square:** start at https://verifylive.net/onboarding.
  - **Another platform:** start at https://verifylive.net/onboarding.
- Sign-up happens on those pages. Never take payment details or create an account in the chat.

## 5. After sign-up

Once they have an account, they can sign in to this plugin's connector (see the connect-and-sign-in skill). Setup steps for each assistant, and fixes for common problems, are at https://verifylive.net/ai-connector.

## Don't

- Don't promise a chargeback guarantee or reimbursement. If asked, say: "Currently, we are not offering a chargeback guarantee or a chargeback reimbursement, but will continue to explore those options so we can deliver more value to our customers."
- Don't claim fraud rates, win rates or results.
- Don't describe how scoring works inside, or which signals it uses.
