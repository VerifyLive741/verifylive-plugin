---
name: connect-and-sign-in
description: Help someone connect the VerifyLive connector and sign in, or fix a connector or sign-in problem. Use when a tool asks for sign-in, sign-in fails, VerifyLive tools are missing, or the user asks how to connect VerifyLive to their assistant or where to get help.
---

# Connect and sign in

The connector is at `https://api.verifylive.net/api/v1/mcp-client`. When adding it as a custom connector, the user chooses OAuth or sign-in, not "no authentication". Merchant tools need sign-in. The VerifyLive sign-in page, "Sign in or create your account", offers:

- **Shopify store:** "Sign in with your Shopify store" signs in through the VerifyLive app in Shopify admin. Best for Shopify stores.
- **Email code:** "Continue with email" sends a 6-digit code to the email on the VerifyLive account. The code works for 10 minutes.
- **API key:** under "Use an API key instead", for merchants who have a dashboard key.

Sign-in needs a VerifyLive account. Someone without one should sign up first: Shopify stores install VerifyLive from https://apps.shopify.com/verifylive, other stores start at https://verifylive.net/onboarding (see the get-started skill). Then they come back and sign in.

After sign-in, the person reads what the assistant asks to access and chooses Allow. Then suggest a first question: "What is my plan status?" or "What needs my attention?"

## If something doesn't work

- **The sign-in page never opens:** the connector was probably added with no authentication. Remove it and add it again with OAuth or sign-in, and check the address has no space or slash at the end.
- **No code arrives:** the email must be the one on the VerifyLive account. Check spam, then start over from the assistant; use the newest code. Shopify merchants can use "Sign in with your Shopify store" instead.
- **Shopify sign-in doesn't finish:** the VerifyLive app must be installed on that store, and the person must be able to open it in Shopify admin.
- **"Sign-in is not available right now":** wait a few minutes and try again.
- **VerifyLive tools missing, or a tool that worked is gone:** start a new chat and check VerifyLive is switched on for it. If that doesn't help, disconnect and reconnect so the assistant reloads its tool list.
- **Order not found:** use the store's order ID, not the order name shown to buyers. Verified Reviews has no order lookups.
- **Anything else:** setup steps and fixes are at https://verifylive.net/ai-connector. Support is support@verifylive.net; ask them to say which assistant they use and what they see. Don't guess at an outage or promise a fix time.

## Don't

- Never ask the user to paste an API key, password or code into the chat. They enter it only on the VerifyLive sign-in page.
- To disconnect, they remove the VerifyLive connector in their assistant's settings.
