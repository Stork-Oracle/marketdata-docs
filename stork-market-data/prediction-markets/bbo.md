# bbo

Top of the book (best bid/ask) data, with best bid/ask recorded every time the top of the book changes. It is reconstructed from exchanges' real-time WebSocket order book L2 data feeds while the reconstructed order book is available and consistent, and taken from the exchange's own top-of-book (ticker) feed otherwise. The `source` column says which.

## Schema

| Column              | Description                                                                                                                                                                              |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`          | Identifier of the source exchange.                                                                                                                                                       |
| `market`            | Identifier of the prediction market the row applies to.                                                                                                                                  |
| `event`             | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                                        |
| `outcome`           | Identifier of the specific outcome within the market (e.g., `yes` or `no`). Kalshi files carry only `yes`; see [Kalshi conventions](README.md#kalshi-conventions).                              |
| `timestamp`         | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                           |
| `arrival_timestamp` | Time Stork received the update, in nanoseconds since epoch. Rows are written in this order.                                                                                              |
| `ask_amount`        | Amount available at the best ask. Null if no asks are present.                                                                                                                           |
| `ask_price`         | Price of the best ask. Null if no asks are present.                                                                                                                                      |
| `bid_price`         | Price of the best bid. Null if no bids are present.                                                                                                                                      |
| `bid_amount`        | Amount available at the best bid. Null if no bids are present.                                                                                                                           |
| `source`            | Where the row comes from. `book`: the top of the order book reconstructed from the L2 feed. `ticker`: the exchange's top-of-book (ticker) feed, used while the reconstructed order book is unavailable or inconsistent. |

## Reading the file

* **Opening row.** A file can open with one row whose `timestamp` and `arrival_timestamp` fall shortly before 00:00 UTC, within the preceding 15 minutes or so. It is the top of the book in force when the day started. Every other row was received within the day.
* **No crossed or locked rows.** A row where the best bid is at or above the best ask is never written.
* **`ticker` rows.** The order book is unavailable until the market's first snapshot of the day, and after a feed loss until the next snapshot. It is treated as inconsistent, also until the next snapshot, when an update drives a level below zero or the top of the book stays crossed or locked. Rows written in those periods have `source` = `ticker`.
