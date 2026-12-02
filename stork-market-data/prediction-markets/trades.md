# trades

Individual trades data collected from exchanges' real-time WebSocket trades data feeds.

## Schema

| Column      | Description                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`  | Identifier of the source exchange.                                                                                                                                            |
| `market`    | Identifier of the prediction market the row applies to.                                                                                                                       |
| `event`     | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                             |
| `outcome`   | Identifier of the specific outcome within the market (e.g., `yes` or `no`).                                                                                                   |
| `timestamp` | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                |
| `id`        | Trade identifier as provided by the exchange. Empty if the exchange does not supply one. Format varies across exchanges: values may be numeric, GUIDs, or arbitrary strings.  |
| `side`      | Side of the liquidity taker (aggressor). `buy` means the taker was buying; `sell` means the taker was selling; `unknown` means the exchange did not provide this information. |
| `price`     | Trade price as provided by the exchange.                                                                                                                                      |
| `amount`    | Trade amount as provided by the exchange.                                                                                                                                     |
