---
hidden: true
---

# Polymarket onchain data

Datasets sourced from Polymarket contracts on Polygon.

{% hint style="warning" %}
Unlike the other prediction market datasets, `block_timestamp` in these tables is in **seconds** since epoch (UTC), not nanoseconds.
{% endhint %}

| Dataset                              | Description                                                        |
| ------------------------------------ | ------------------------------------------------------------------ |
| [order\_filled](order_filled.md)     | One row per side of every fill: granular, leg-by-leg trade history |
| [orders\_matched](orders_matched.md) | One row per taker order: coarser, taker-centric trade flow         |
| [user\_balances](user_balances.md)   | Current outcome-token holdings per wallet                          |
| [user\_positions](user_positions.md) | Positions with average entry price and realized PnL                |
