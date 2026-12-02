# book\_snapshot\_5

The same reconstructed format as book\_snapshot\_10, limited to levels \[0] through \[4].

| Column name                                                                                                               | Nullable | Description                                          |
| ------------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------------------------------------- |
| exchange                                                                                                                  | No       | Venue, as in trades.                                 |
| symbol                                                                                                                    | No       | Token pair, as in trades.                            |
| timestamp                                                                                                                 | No       | Source timestamp in nanoseconds since epoch.         |
| market\_id                                                                                                                | No       | Exact book market.                                   |
| asks\[0].price\_per\_token, asks\[0].base\_amount, bids\[0].price\_per\_token, bids\[0].base\_amount … through level \[4] | Yes      | Flattened top five levels. Missing levels are empty. |
| book\_status                                                                                                              | No       | Validity of the reconstructed book.                  |

<br>

The snapshot datasets are available only for markets and periods with sufficient L2 source data.

<br>
