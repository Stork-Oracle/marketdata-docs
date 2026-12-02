# user\_positions

Tracks each wallet's outcome-token positions along with position-level PnL data, including average entry price and realized profit and loss. One record per user / outcome-token position.

## Schema

| Column         | Description                                                                    |
| -------------- | ------------------------------------------------------------------------------ |
| `id`           | Position identifier, formed as `{user_address}-{token_id}`.                    |
| `user`         | Wallet address holding the position.                                           |
| `token_id`     | Outcome token identifier.                                                      |
| `amount`       | Current open position size, in outcome-token shares.                           |
| `avg_price`    | Average entry price per share for the open position.                           |
| `realized_pnl` | Realized profit and loss for the position, in USDC.                            |
| `total_bought` | Cumulative amount of outcome tokens bought into the position.                  |
| `block_range`  | Block range over which this version of the record is valid (indexer metadata). |
| `vid`          | Internal version identifier for the position record (indexer metadata).        |
