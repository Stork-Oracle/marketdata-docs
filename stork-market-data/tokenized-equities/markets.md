# markets

Reference information for each executable liquidity source. A router or aggregator is identified separately from the pool or book supplying the execution.

| Column name           | Nullable | Description                                                                                                                                                   |
| --------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| market\_id            | No       | Stable Stork ID for the pool, order book, RFQ market or primary market.                                                                                       |
| exchange              | No       | Venue at protocol level, as in trades.                                                                                                                        |
| symbol                | No       | Token pair, as in trades.                                                                                                                                     |
| market\_type          | No       | amm, orderbook, rfq, or primary.                                                                                                                              |
| chain\_id             | No       | Execution or settlement chain.                                                                                                                                |
| base\_asset\_id       | No       | Exact contract or mint address of the tokenized equity.                                                                                                       |
| base\_decimals        | No       | Precision of the base asset.                                                                                                                                  |
| quote\_asset\_id      | No       | Exact contract or mint address of the quote asset.                                                                                                            |
| quote\_symbol         | No       | Ticker of the quote asset.                                                                                                                                    |
| quote\_decimals       | No       | Precision of the quote asset.                                                                                                                                 |
| quote\_instrument\_id | Yes      | instrument\_id of the quote asset when it is itself a tokenized equity. Empty otherwise.                                                                      |
| market\_address       | Yes      | Pool or contract address. Empty for a market with no contract of its own.                                                                                     |
| source\_market\_id    | Yes      | Market identifier supplied by the venue, e.g. a Uniswap V4 pool ID or a Hyperliquid spot pair.                                                                |
| fee\_rate\_bps        | Yes      | Current taker fee rate. Some pools change their fee between trades; the fee on each trade is trades.fee\_rate\_bps. Empty when the fee depends on the trader. |
| status                | No       | active, paused, or closed.                                                                                                                                    |

<br>
