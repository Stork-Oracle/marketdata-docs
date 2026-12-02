# incremental\_book\_l2

Incremental order book L2 updates collected from exchanges' real-time WebSocket order book L2 data feeds. This data is as deep and granular as the underlying real-time data source.

Exchanges' real-time feeds usually publish multiple order book level updates in a single message, which you can recognize by grouping rows by the `arrival_timestamp` field if needed.

{% hint style="warning" %}
Start each file at its first `is_snapshot=true` row. The Kalshi feed is resubscribed shortly after 00:00 UTC, which produces a fresh snapshot for every market, so a day's file almost always opens with a snapshot. Rarely, a file opens with a few non-snapshot rows: these continue the book from the end of the previous day's file. Apply them if you carry the book over from that file; otherwise skip them until the first snapshot.
{% endhint %}

## Schema

| Column              | Description                                                                                                                                                                                                                                                                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`          | Identifier of the source exchange.                                                                                                                                                                                                                                                                         |
| `market`            | Identifier of the prediction market the row applies to.                                                                                                                                                                                                                                                    |
| `event`             | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                                                                                                                                                          |
| `outcome`           | Identifier of the specific outcome within the market (e.g., `yes` or `no`). Kalshi files carry only `yes`; see [Kalshi conventions](README.md#kalshi-conventions).                                                                                                                                                |
| `timestamp`         | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                                                                                                                                             |
| `arrival_timestamp` | Time Stork received the update, in nanoseconds since epoch. Rows are written in this order.                                                                                                                                                                                                                |
| `is_snapshot`       | Whether the update is part of an order book snapshot. `true` means the update belongs to a snapshot; `false` means it is an incremental update. When transitioning from non-snapshot to snapshot, discard the existing order book state and remove all levels before applying the new snapshot.            |
| `side`              | Side of the order book the update applies to. `bid` is the buy side; `ask` is the sell side.                                                                                                                                                                                                               |
| `price`             | Price level being updated.                                                                                                                                                                                                                                                                                 |
| `amount`            | Absolute amount at the price level after the update (not a delta). An amount of `0` means the level should be removed. Kalshi publishes relative changes; Stork replays the book and writes the resulting amount.                                                                                           |

## Reading the file

* **Snapshots recur during the day.** The exchange sends a fresh snapshot after every resubscription, so a file usually holds several snapshot runs. Each one replaces the book. Two snapshot runs can follow each other with no update in between.
* **Empty snapshots.** When the exchange sends an empty snapshot, any levels still on the book are removed with `amount=0` rows, and the first update after it is written with `is_snapshot=true`; it is the complete book at that moment.
* **Feed loss clears the book.** When the order book feed for a market is lost, one `amount=0` row is written for every resting level, with `timestamp` equal to `arrival_timestamp`. No further rows are written for the market until its next snapshot.
* **Order by arrival.** Rows are in `arrival_timestamp` order. The exchange `timestamp` can step backwards, for example when the exchange flushes a backlog of updates that all carry an older timestamp. Apply rows in file order.
