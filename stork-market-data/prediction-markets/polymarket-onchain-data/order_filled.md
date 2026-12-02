# order\_filled

Records each time a Polymarket order is partially or fully filled. A single trade generates one row per side, so a buy crossed against an equal sell yields two rows: one written from the buyer's vantage point and one from the seller's. This makes the dataset the right source for granular, leg-by-leg trade history.

## Schema

| Column             | Description                                                                     |
| ------------------ | ------------------------------------------------------------------------------- |
| `id`               | Identifier for the fill event as captured from the source.                      |
| `block_number`     | Polygon block height at which the fill was recorded.                            |
| `block_timestamp`  | Timestamp of the block, in seconds since epoch (UTC).                           |
| `transaction_hash` | Hash of the transaction that carried the fill.                                  |
| `address`          | Address of the Polymarket contract that emitted the fill.                       |
| `user_id`          | Wallet address whose order was filled.                                          |
| `asset`            | ERC-1155 outcome-token id for the side being traded.                            |
| `amount_usdc`      | Notional of the fill, denominated in USDC.                                      |
| `amount_shares`    | Count of outcome-token shares transacted in the fill.                           |
| `price`            | Per-share execution price, on a 0–1 scale.                                      |
| `tx_type`          | Type of the originating transaction (e.g., `TRADE`).                            |
| `side`             | Direction of this wallet's order: `buy` or `sell`.                              |
| `order_hash`       | Hash of the order that was filled.                                              |
| `counterparty_id`  | Wallet address on the opposing side of the fill.                                |
| `order_type`       | Role of this order in the match: `maker` or `taker`.                            |
| `fee`              | Fee charged on the fill, in USDC.                                               |
| `builder`          | Address of the builder credited on the fill, when one applies. Empty otherwise. |
