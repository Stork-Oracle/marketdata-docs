---
hidden: true
---

# Perpetual Futures

This schema defines the perpetual futures market datasets Stork provides and how they are delivered. The same datasets are available in two delivery modes: **Historical** (flat files) and **Real-Time** (streaming). The per-dataset schemas are transport-agnostic; only encoding and delivery mechanics differ between modes.

## Field encoding conventions

| Setting            | Value                                                                |
| ------------------ | -------------------------------------------------------------------- |
| Decimal mark       | `.` (dot)                                                            |
| Date/time format   | Nanoseconds since epoch, unless a field description states otherwise |
| Date/time timezone | UTC                                                                  |
| Empty values       | Empty string in CSV; `null` or omitted in JSON                       |

## Delivery: Historical (flat files)

Historical data is delivered as compressed CSV files served from an S3-compatible endpoint.

| Setting          | Value       |
| ---------------- | ----------- |
| Column delimiter | `,` (comma) |
| New line marker  | `\n` (LF)   |

Additional delivery options are available on request.

## Delivery: Real-time (streaming)

Real-time data is delivered over a WebSocket connection. A client opens a single connection, authenticates, and subscribes to one or more channels; matching updates are then pushed as JSON messages until the client unsubscribes or disconnects.

## Datasets

| Dataset                                         | Description                                         |
| ----------------------------------------------- | --------------------------------------------------- |
| [incremental\_book\_L2](incremental_book_l2.md) | Full-depth incremental order book updates           |
| [book\_snapshot\_10](book_snapshot_10.md)       | Top 10 levels per side, recorded on every change    |
| [book\_snapshot\_5](book_snapshot_5.md)         | Top 5 levels per side, recorded on every change     |
| [bbo](bbo.md)                                   | Best bid and offer                                  |
| [trades](trades.md)                             | Individual trades                                   |
| [derivative\_ticker](derivative_ticker.md)      | Funding, open interest, mark, index, and last price |

