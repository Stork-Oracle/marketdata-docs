# incremental\_book\_l2

Incremental order-book L2 updates for tokenized spot markets that actually maintain an order book. This extends the identically named perpetual futures dataset, with price and amount named price\_per\_token and base\_amount.

The feed is as deep and granular as its source. Multiple level updates may appear in one source message. As in the perp feed, updates received before the first snapshot after a connection restart must not be applied to an uninitialized book.

| Column name        | Nullable | Description                                                                                                            |
| ------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------- |
| exchange           | No       | Venue, as in trades.                                                                                                   |
| symbol             | No       | Token pair, as in trades.                                                                                              |
| timestamp          | No       | Source timestamp in nanoseconds since epoch; falls back to arrival\_timestamp.                                         |
| is\_snapshot       | No       | true for a level in an initializing snapshot; false for an incremental update. A new snapshot replaces the prior book. |
| side               | No       | bid or ask.                                                                                                            |
| price\_per\_token  | No       | Price level in quote-asset units per base token.                                                                       |
| base\_amount       | No       | Absolute base-token size at that level after the update; 0 removes it.                                                 |
| market\_id         | No       | Exact order-book market.                                                                                               |
| source\_sequence   | Yes      | Venue sequence number, if supplied.                                                                                    |
| block\_number      | Yes      | Block or slot of the update, for an onchain book.                                                                      |
| transaction\_index | Yes      | Position of the transaction within the block, for an onchain book.                                                     |
| event\_index       | Yes      | Position of the update's event, as in trades, for an onchain book.                                                     |
| snapshot\_id       | No       | Identifier of the snapshot on which subsequent updates depend.                                                         |
| book\_status       | No       | valid, gap, or reset.                                                                                                  |
| source\_event\_id  | Yes      | Native message or event ID when supplied.                                                                              |

<br>

A sequence gap invalidates the reconstructed book until a new valid snapshot or another source-supported resynchronization. An onchain book has no venue sequence number, and many updates share one block timestamp; block\_number, transaction\_index and event\_index order its updates, as they do in trades.

The book datasets carry no per-share columns. To compare books across issuers, divide price\_per\_token by the instrument's shares\_per\_token.

<br>
