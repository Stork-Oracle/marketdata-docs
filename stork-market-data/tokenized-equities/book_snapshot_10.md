# book\_snapshot\_10

Top 10 bid and ask levels reconstructed from incremental\_book\_L2. A row is recorded when any tracked top 10 level changes. Crossed levels are removed during reconstruction, consistent with Stork's perp product.

| Column name                                                                                                               | Nullable | Description                                                                            |
| ------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------- |
| exchange                                                                                                                  | No       | Venue, as in trades.                                                                   |
| symbol                                                                                                                    | No       | Token pair, as in trades.                                                              |
| timestamp                                                                                                                 | No       | Source timestamp in nanoseconds since epoch, with the same fallback convention.        |
| market\_id                                                                                                                | No       | Exact book market.                                                                     |
| asks\[0].price\_per\_token, asks\[0].base\_amount, bids\[0].price\_per\_token, bids\[0].base\_amount … through level \[9] | Yes      | Flattened top 10 levels. Asks ascend by price; bids descend. Missing levels are empty. |
| book\_status                                                                                                              | No       | Indicates whether the underlying book was valid at this snapshot.                      |
