# bbo

Best bid and ask reconstructed from a valid order book, recorded when the top of the book changes. This follows the perpetual futures bbo dataset, with prices and amounts named per token. It applies to order-book markets only.

| Column name            | Nullable | Description                                                      |
| ---------------------- | -------- | ---------------------------------------------------------------- |
| exchange               | No       | Venue, as in trades.                                             |
| symbol                 | No       | Token pair, as in trades.                                        |
| timestamp              | No       | Source timestamp in nanoseconds since epoch.                     |
| ask\_base\_amount      | Yes      | Base-token amount at the best ask; empty when no ask is present. |
| ask\_price\_per\_token | Yes      | Best ask; empty when no ask is present.                          |
| bid\_price\_per\_token | Yes      | Best bid; empty when no bid is present.                          |
| bid\_base\_amount      | Yes      | Base-token amount at the best bid; empty when no bid is present. |
| market\_id             | No       | Exact order-book market.                                         |
| book\_status           | No       | Validity of the reconstructed book.                              |

No bbo row is synthesized from an AMM pool.
