---
hidden: true
---

# resolution

Market resolution information for prediction markets. A row is published once the market has been settled, capturing when and how it was resolved, the source consulted, the resolved outcome, and the payout that applies. Use this dataset to attribute settled trades to their final outcomes and to audit resolution timelines and sources.

{% hint style="info" %}
This dataset is not delivered through the download API, which serves `incremental_book_l2`, `bbo` and `trade`. See [Prediction Markets](README.md#datasets).
{% endhint %}

## Schema

| Column                 | Description                                                                                                                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`             | Identifier of the source exchange / venue.                                                                                                                                                                            |
| `market`               | Identifier of the prediction market the resolution applies to.                                                                                                                                                        |
| `event`                | Identifier of the event that the market belongs to. Empty if the exchange does not have an event for this market.                                                                                                     |
| `outcome`              | Identifier of the specific outcome within the market (e.g., `yes` or `no`).                                                                                                                                           |
| `resolution_timestamp` | Timestamp the market was resolved on the venue, in nanoseconds since epoch. Empty if the venue did not provide one.                                                                                                   |
| `resolved_outcome`     | The outcome the market resolved to. For binary markets this is `yes` / `no`; for multi-outcome markets it is the winning outcome identifier. Empty if the market was voided or has not yet resolved.                  |
| `resolution_source`    | The source the venue used to determine the resolution (e.g., on-chain oracle, official data feed, designated resolver, manual review). Empty if the venue does not disclose a source.                                 |
| `payout_value`         | Numeric payout per share applied to the `resolved_outcome` (typically `0` or `1` for binary markets, or a fraction between them for partial / scalar resolutions). Empty if the venue did not provide a payout value. |
| `resolution_status`    | Lifecycle status of the resolution: `resolved`, `disputed`, `voided`, or `pending`. Use to filter out non-final rows when reconstructing settled outcomes.                                                            |
