---
name: connect-and-sign-in
description: Help a VerifyLive merchant connect the VerifyLive connector and sign in, or fix a sign-in problem. Use when a tool asks for sign-in, sign-in fails, or the user asks how to connect VerifyLive to their assistant.
---

# Connect and sign in

The connector is at `https://api.verifylive.net/api/v1/mcp-client`. Merchant tools need sign-in. The sign-in page offers:

- **Shopify store:** "Continue with Shopify" signs in through the VerifyLive app in Shopify admin. Best for Shopify stores.
- **Email code:** a 6-digit code sent to the email on the VerifyLive account.
- **API key:** under "Use an API key instead", for merchants who have a dashboard key.

The page also has "New to VerifyLive? Start free trial" for stores without an account (see the get-started skill).

After sign-in, the merchant reads what the assistant asks to access and chooses Allow.

## If sign-in fails

- **No code arrives:** the email must be the one on the VerifyLive account. Shopify merchants should use "Continue with Shopify" instead.
- **Shopify sign-in doesn't finish:** the VerifyLive app must be installed on that store, and the person must be able to open it in Shopify admin.
- **A tool that worked is missing:** disconnect and reconnect the connector so the assistant reloads its tool list.
- Anything else: https://verifylive.net/ai-connector, or support@verifylive.net.

## Don't

- Never ask the user to paste an API key, password or code into the chat. They enter it only on the VerifyLive sign-in page.
- To disconnect, they remove the VerifyLive connector in their assistant's settings.
