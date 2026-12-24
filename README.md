# ZECZO for Claude

ZECZO is a private, self-custody Zcash (ZEC) wallet. This plugin connects Claude to your ZECZO wallet so Claude can teach you about Zcash, tell you the ZEC price, and draft payments, bill splits and payment requests. **Claude never sends money.** Every draft waits in your ZECZO app until you review it and send it yourself.

Full guide: [zeczo.com/claude](https://zeczo.com/claude)

In Claude Code:

```
/plugin install zeczo --marketplace dberger111/zeczo-claude
```

## What's inside

- **Connector:** ZECZO's remote MCP server at `https://zeczo.com/mcp/claude`. You sign in once by approving a short code in the ZECZO app (Profile → AI agents → Enter a sign-in code).
- **Skill (`zeczo-wallet`):** how Claude uses ZECZO's tools and tells you where drafts appear.

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `learn_zcash` | Reads ZECZO's lessons on Zcash, privacy and the wallet | No |
| `zec_price` | The current ZEC price in U.S. dollars | No |
| `draft_payment` | Drafts a payment for you to review and send in ZECZO | Creates a draft |
| `draft_split` | Drafts a split bill | Creates a draft |
| `draft_payment_for_request` | Reads a payment request link and drafts that payment | Creates a draft |
| `request_payment` | Drafts a request to be paid, for you to approve in ZECZO | Creates a draft |
| `payment_request_status` | Whether you approved a request, and its link | No |

## What it sends and where

The plugin runs no code on your computer. Claude talks only to `zeczo.com`, and only through the tools above. ZECZO keeps which agent you connected, what you allowed, a scrambled record of its sign-ins, and the drafts and requests it makes. Claude never receives your recovery phrase, keys, balance, history, addresses or contacts. Details: [ZECZO Privacy Policy](https://zeczo.com/legal/privacy).

## Requirements

A ZECZO wallet (free to join; private beta at [zeczo.com](https://zeczo.com)).

## Support

support@zeczo.com · ZECZO is offered by UpLevel Labs, Inc. It is not made, endorsed or sponsored by Anthropic.
