# Prediction Markets

This schema defines the prediction market datasets Stork provides and how it delivers them. Prediction Market data is currently only available as **Historical** (flat files). The per-dataset schemas are transport-agnostic; only encoding and delivery mechanics differ between modes.

## CSV format details

| Setting            | Value                    |
| ------------------ | ------------------------ |
| Column delimiter   | `,` (comma)              |
| New line marker    | `\n` (LF)                |
| Decimal mark       | `.` (dot)                |
| Date/time format   | Nanoseconds since epoch  |
| Date/time timezone | UTC                      |

## Delivery

Flat files deliver historical market data as compressed CSV files served from an S3-compatible endpoint. Additional delivery options are available on request.

## Datasets

| Dataset                                         | Description                                      |
| ----------------------------------------------- | ------------------------------------------------ |
| [markets](markets.md)                           | Market metadata; every other table references it |
| [incremental\_book\_L2](incremental_book_l2.md) | Full-depth incremental order book updates        |
| [book\_snapshot\_10](book_snapshot_10.md)       | Top 10 levels per side                           |
| [book\_snapshot\_5](book_snapshot_5.md)         | Top 5 levels per side                            |
| [bbo](bbo.md)                                   | Best bid and offer                               |
| [trades](trades.md)                             | Individual trades                                |
| [resolution](resolution.md)                     | How and when markets settled                     |
