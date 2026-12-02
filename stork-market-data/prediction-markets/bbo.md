# bbo

Top of the book (best bid/ask) data reconstructed from exchanges' real-time WebSocket order book L2 data feeds, with best bid/ask recorded every time the top of the book changes.

## Schema

| Column       | Description                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `exchange`   | Identifier of the source exchange.                                                                                             |
| `market`     | Identifier of the prediction market the row applies to.                                                                        |
| `event`      | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.              |
| `outcome`    | Identifier of the specific outcome within the market (e.g., `yes` or `no`).                                                    |
| `timestamp`  | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one. |
| `ask_amount` | Amount available at the best ask as provided by the exchange. Empty if no asks are present.                                    |
| `ask_price`  | Price of the best ask as provided by the exchange. Empty if no asks are present.                                               |
| `bid_price`  | Price of the best bid as provided by the exchange. Empty if no bids are present.                                               |
| `bid_amount` | Amount available at the best bid as provided by the exchange. Empty if no bids are present.                                    |
