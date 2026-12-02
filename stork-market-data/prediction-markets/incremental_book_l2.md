# incremental\_book\_l2

Incremental order book L2 updates collected from exchanges' real-time WebSocket order book L2 data feeds. This data is as deep and granular as the underlying real-time data source.

Exchanges' real-time feeds usually publish multiple order book level updates in a single message, which you can recognize by grouping rows by the `arrival_timestamp` field if needed.

{% hint style="warning" %}
Files may contain non-snapshot updates before the first snapshot. Skip these rows until you encounter the first `is_snapshot=true` row. These are buffered updates received before the exchange sent the initial snapshot after a connection restart.
{% endhint %}

## Schema

| Column        | Description                                                                                                                                                                                                                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`    | Identifier of the source exchange.                                                                                                                                                                                                                                                                         |
| `market`      | Identifier of the prediction market the row applies to.                                                                                                                                                                                                                                                    |
| `event`       | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                                                                                                                                                          |
| `outcome`     | Identifier of the specific outcome within the market (e.g., `yes` or `no`).                                                                                                                                                                                                                                |
| `timestamp`   | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                                                                                                                                             |
| `is_snapshot` | Whether the update is part of the initial order book snapshot. `true` means the update belongs to the snapshot; `false` means it is an incremental update. When transitioning from non-snapshot to snapshot, discard the existing order book state and remove all levels before applying the new snapshot. |
| `side`        | Side of the order book the update applies to. `bid` is the buy side; `ask` is the sell side.                                                                                                                                                                                                               |
| `price`       | Price level being updated.                                                                                                                                                                                                                                                                                 |
| `amount`      | Absolute amount at the price level as provided by the exchange (not a delta). An amount of `0` means the level should be removed.                                                                                                                                                                          |
