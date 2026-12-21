---
name: verified-reviews
description: Check that a product review came from a customer who bought the product, and record a proof; look up a proof; or see this month's review-proof usage. Use when a merchant asks to verify a review, check a reviewer, or count review proofs.
---

# Verified reviews

A proof shows that the reviewer bought the product. It does not rate the review or judge the opinion.

## Verify a review

1. Collect: the reviewer's customer id on the store (not an email), the order id and the product id, plus the review id or the review text.
2. Confirm with the merchant before calling, because this records a proof.
3. Call `vlive_verify_review`. Set `purchaseAttested` only if the merchant says they confirmed the purchase themselves. The proof will then say the purchase was confirmed by the merchant, not verified.
4. If the purchase is found, give the proof id and the public proof record. If the tool returns `not_a_verified_purchaser`, say that no matching purchase was found.

## Look up a proof

Call `vlive_review_proof` with the proof id. Another store's proof reads as not found.

## Usage

Call `vlive_review_usage` for this month's proof count and, on the Verified Reviews plan, the monthly limit.

Verified Reviews is included on Growth+ and Business, and sold alone as the Verified Reviews plan. Shield Lite doesn't include it.
