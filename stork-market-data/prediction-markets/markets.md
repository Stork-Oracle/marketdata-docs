---
hidden: true
---

# markets

The market is the most granular entity in the schema; every other table references it. Use this table to look up metadata for each prediction market: the event or series a market belongs to (when applicable), the market's URL on the venue, and the full description text including edge cases and resolution criteria.

{% hint style="info" %}
This dataset is not delivered through the download API, which serves `incremental_book_l2`, `bbo` and `trade`. See [Prediction Markets](README.md#datasets).
{% endhint %}

## Schema

| Column        | Description                                                                                                                                        |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exchange`    | Identifier of the venue the market is listed on.                                                                                                   |
| `market`      | Stable identifier for the market. Every other table references this value.                                                                         |
| `event`       | Identifier of the event the market belongs to. Empty if the exchange does not have an event for this market.                                       |
| `series`      | Identifier of the series this market belongs to (e.g., a recurring weekly question). Empty if the exchange does not have a series for this market. |
| `url`         | Canonical URL for the market in the venue's UI (Kalshi, etc.).                                                                                     |
| `description` | Full market description text, including resolution criteria and edge cases. Mirrors what is shown on the venue's market page.                      |
