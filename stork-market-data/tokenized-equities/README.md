---
hidden: true
---

# Tokenized Equities

This schema defines the tokenized equity spot market datasets Stork provides and how they are delivered. It extends Stork's perpetual futures market data conventions while accounting for onchain execution, AMM liquidity, and multiple tokens referencing the same underlying stock.

The core product consists of:

* A unified trades dataset across order books, AMMs, observable RFQ executions, and primary-market creations and redemptions.
* Native order-book data for markets with resting bids and asks.
* Pool state and liquidity events for AMMs.
* Reference data that identifies the exact issuer token, underlying equity, and execution market.

This specification covers onchain venues.

One token does not always represent one share. Where Stork's perpetual futures datasets have price and amount, these datasets have price\_per\_token and base\_amount, and trades adds shares\_per\_token and price\_per\_share.

An AMM pool does not produce order-book updates. This specification does not include normalized executable quotes or normalized depth.

### Field encoding conventions

| Convention                          | Definition                                                                                                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Decimal mark                        | .                                                                                                                                                                         |
| Date and time                       | Nanoseconds since epoch unless stated otherwise                                                                                                                           |
| Timezone                            | UTC                                                                                                                                                                       |
| Historical encoding                 | Empty string for unavailable values in CSV                                                                                                                                |
| Streaming encoding                  | null or omitted for unavailable values in JSON                                                                                                                            |
| Nullable columns                    | Every table marks the columns that can be empty and says when they are                                                                                                    |
| Exact onchain token amounts         | Integers in the asset's smallest unit, encoded as strings to preserve precision                                                                                           |
| Prices and decimal-adjusted amounts | Decimal strings in JSON                                                                                                                                                   |
| Prices                              | Quote-asset units per base token, unless the column name says per share                                                                                                   |
| Fees                                | Basis points                                                                                                                                                              |
| Chain identifiers                   | CAIP-2 where one exists, e.g. eip155:1 for Ethereum or solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp for Solana; otherwise a documented Stork value such as hyperliquid:mainnet |
| Addresses                           | EVM addresses in lower-case hex; Solana addresses in base58                                                                                                               |
| extra\_fields                       | A JSON object; a JSON string in CSV                                                                                                                                       |

As in Stork's perpetual futures product, timestamp is the source timestamp when available and otherwise falls back to arrival\_timestamp. Onchain records additionally identify whether that source timestamp came from a venue event or a block or slot.

### Delivery

#### Historical flat files

Historical data is delivered as compressed CSV files from an S3-compatible endpoint. The column delimiter is a comma and the newline marker is LF. Files are partitioned by dataset, date, and, where useful, exchange or chain. Additional delivery options can be agreed with the customer.

trades files are sorted as described under Ordering. arrival\_timestamp is empty in files backfilled from chain history.

#### Real-time streaming

Real-time data is delivered over WebSocket. A client authenticates, subscribes to one or more datasets and markets, and receives JSON updates. Historical and real-time delivery use the same field definitions.

Onchain live data can change status as a transaction is confirmed or finalized. A reverted execution is identified by its event\_id and sent as a correction; it is not silently retained as a final trade.

### Identifiers

| Field                 | Definition                                                                                                                                                                                                        |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| underlying\_asset\_id | Stable identifier for the referenced equity or ETF. It is separate from its ticker.                                                                                                                               |
| instrument\_id        | A specific issuer's token on a specific chain. NVDA tokens from two issuers have different IDs, and so does one issuer's token on two chains.                                                                     |
| market\_id            | The exact pool, order book, RFQ market or primary market. It combines the chain with the market's address or the venue's own market identifier.                                                                   |
| exchange              | The venue at protocol level, e.g. uniswap\_v3, raydium\_clmm, hyperliquid\_spot.                                                                                                                                  |
| symbol                | The token pair as BASE/QUOTE, built from the two token symbols, e.g. NVDAx/USDC. For display only: token symbols are not unique across issuers. The venue's own symbol, if any, is in markets.source\_market\_id. |
| event\_id             | Stork-generated identifier of one execution, unique and stable across re-collection.                                                                                                                              |

The tokenized equity is the base asset. When both assets of a market are tokenized equities, the market defines which is the base. The contract or mint addresses of the base and quote assets are attributes of the market and are held in markets.

Instruments sharing an underlying equity are not presumed to have identical legal rights, backing, or redemption terms.

<br>
