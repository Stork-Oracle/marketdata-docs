# derivative\_ticker

Derivative instrument ticker info (open interest, funding, mark price, index price) collected from exchanges' real-time WebSocket instruments and tickers data feeds. A row is added any time any of the tracked values changes.

{% hint style="info" %}
Funding fields describe **upcoming** funding events relative to the message timestamp:

* `funding_timestamp` is the next funding event time (the immediately upcoming event, not a previously settled one).
* `funding_rate` is the rate for that next event, and can change until the event occurs.
* `predicted_funding_rate`, when present, estimates the funding event after the next one.
{% endhint %}

## Schema

| Column                   | Description                                                                                                                                                                                                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`               | Identifier of the source exchange.                                                                                                                                                                                                                                                |
| `symbol`                 | Instrument symbol as provided by the exchange.                                                                                                                                                                                                                                    |
| `timestamp`              | Exchange-provided timestamp in nanoseconds since epoch. Falls back to `arrival_timestamp` if the exchange does not supply one.                                                                                                                                                    |
| `funding_timestamp`      | Timestamp of the next funding event in nanoseconds since epoch. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                        |
| `funding_rate`           | Predicted funding rate for the next funding event. The value can fluctuate until the event occurs; the final value just before `funding_timestamp` is the one applied by the exchange. Empty if the exchange does not provide one or did not include an update at this timestamp. |
| `predicted_funding_rate` | Estimated funding rate for the funding event following the next one. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                   |
| `open_interest`          | Current open interest. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                                                                 |
| `last_price`             | Last traded price of the instrument. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                                                   |
| `index_price`            | Index price of the instrument. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                                                         |
| `mark_price`             | Mark price of the instrument. Empty if the exchange does not provide one or did not include an update at this timestamp.                                                                                                                                                          |
