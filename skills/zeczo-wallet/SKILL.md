---
name: zeczo-wallet
description: Use when the person asks about Zcash (ZEC) or wants to pay, split a bill with, or ask to be paid by someone using their ZECZO wallet. Explains how ZECZO's tools work and where drafts appear.
---

# Using ZECZO with Claude

ZECZO is a private, self-custody Zcash (ZEC) wallet on the person's phone. The ZECZO connector can teach Zcash, give the ZEC price, and prepare drafts. It cannot send, move or spend money, and it cannot see the person's balance, history, addresses or contacts.

## Paying someone

1. Use `draft_payment` with a ZECZO @name (for example `@maria`) or a Zcash address, and the amount. Amounts are in U.S. dollars unless the person says ZEC.
2. Tell the person the draft is waiting in ZECZO: **Wallet → Waiting for you** at the top of the screen, then **Review** and **Send**. Nothing is sent until they do.
3. Never say a payment was sent. Say it was drafted.

If the person pastes a payment request (a `zcash:` link or a ZECZO request link), use `draft_payment_for_request` with the whole link.

## Splitting a bill

Use `draft_split` with the total and the number of people. The person opens the draft in ZECZO and sends each friend their own pay link.

## Asking to be paid

Use `request_payment` with the amount and what it's for. The person approves it in ZECZO first. Then `payment_request_status` returns the payment link to share. It says whether the request was approved, not whether it was paid.

## Learning about Zcash

Use `learn_zcash` with no topic to list ZECZO's lessons, or with a topic to read one. Use `zec_price` for the current price. Don't present the price as advice to buy or sell.

## Words ZECZO uses

Say "recovery phrase" (never ask anyone for it), "private" for shielded payments, and "@name" for a ZECZO username. ZECZO never asks for a recovery phrase, and neither should Claude.
