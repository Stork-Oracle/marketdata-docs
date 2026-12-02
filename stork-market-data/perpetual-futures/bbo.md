# bbo

Top of the book (best bid/ask) data reconstructed from exchanges' real-time WebSocket order book L2 data feeds, with the best bid and ask recorded whenever the top of the book changes.

## Schema

| Column       | Description                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `exchange`   | Identifier of the source exchange.                                                                                             |
| `symbol`     | Instrument symbol as provided by the exchange.                                                                                 |
| `timestamp`  | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one. |
| `ask_amount` | Amount available at the best ask as provided by the exchange. Empty if no asks are present.                                    |
| `ask_price`  | Price of the best ask as provided by the exchange. Empty if no asks are present.                                               |
| `bid_price`  | Price of the best bid as provided by the exchange. Empty if no bids are present.                                               |
| `bid_amount` | Amount available at the best bid as provided by the exchange. Empty if no bids are present.                                    |
