# trades

Individual trades data collected from exchanges' real-time WebSocket trades data feeds.

## Schema

| Column      | Description                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`  | Identifier of the source exchange.                                                                                                                                            |
| `symbol`    | Instrument symbol as provided by the exchange.                                                                                                                                |
| `timestamp` | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                |
| `id`        | Trade identifier as provided by the exchange. Empty if the exchange does not supply one. Format varies across exchanges: values may be numeric, GUIDs, or arbitrary strings.  |
| `side`      | Side of the liquidity taker (aggressor). `buy` means the taker was buying; `sell` means the taker was selling; `unknown` means the exchange did not provide this information. |
| `price`     | Trade price as provided by the exchange.                                                                                                                                      |
| `amount`    | Trade amount as provided by the exchange.                                                                                                                                     |
