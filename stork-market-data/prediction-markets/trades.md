# trades

Individual trades data collected from exchanges' real-time WebSocket trades data feeds.

{% hint style="info" %}
In the download API this dataset is named `trade`.
{% endhint %}

Each trade appears once: trades are deduplicated on `id`. Rows are in `arrival_timestamp` order.

## Schema

| Column              | Description                                                                                                                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`          | Identifier of the source exchange.                                                                                                                                            |
| `market`            | Identifier of the prediction market the row applies to.                                                                                                                       |
| `event`             | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                             |
| `outcome`           | Identifier of the specific outcome within the market (e.g., `yes` or `no`). Kalshi files carry only `yes`; see [Kalshi conventions](README.md#kalshi-conventions).                   |
| `timestamp`         | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                |
| `arrival_timestamp` | Time Stork received the trade, in nanoseconds since epoch. Rows are written in this order.                                                                                    |
| `id`                | Trade identifier as provided by the exchange. Empty if the exchange does not supply one. Format varies across exchanges: values may be numeric, GUIDs, or arbitrary strings.  |
| `side`              | Side of the liquidity taker (aggressor). `buy` means the taker was buying; `sell` means the taker was selling; `unknown` means the exchange did not provide this information. For Kalshi, `buy` means the taker bought YES and `sell` means the taker bought NO. |
| `price`             | Trade price as provided by the exchange. For Kalshi, the YES price.                                                                                                           |
| `amount`            | Trade amount as provided by the exchange. Can be fractional.                                                                                                                  |
