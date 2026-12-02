# orders\_matched

Records each time a taker order is crossed against one or more resting maker (limit) orders. A taker order that sweeps several maker orders collapses into a single row, regardless of how many makers it consumed. Compared with [order\_filled](/broken/pages/f401a560d2c0360ef44662b75661854c6c9b4bd8), this gives a coarser, taker-centric view of trade flow.

## Schema

| Column             | Description                                                            |
| ------------------ | ---------------------------------------------------------------------- |
| `id`               | Identifier for the match event as captured from the source.            |
| `block_number`     | Polygon block height at which the match was recorded.                  |
| `block_timestamp`  | Timestamp of the block, in seconds since epoch (UTC).                  |
| `transaction_hash` | Hash of the transaction that carried the match.                        |
| `address`          | Address of the Polymarket contract that emitted the match.             |
| `user_id`          | Wallet that submitted the taker order.                                 |
| `asset`            | ERC-1155 outcome-token id being traded.                                |
| `amount_usdc`      | Aggregate value of the matched trade across all maker orders, in USDC. |
| `amount_shares`    | Aggregate outcome-token shares filled across all maker orders.         |
| `price`            | Effective price per share, expressed between 0 and 1.                  |
| `tx_type`          | Type of the originating transaction (e.g., `TRADE`).                   |
| `side`             | Direction of the taker order: `buy` or `sell`.                         |
| `order_hash`       | Hash of the taker order that triggered the match.                      |
