# Prediction Markets

This section defines the prediction market datasets Stork provides and how it delivers them. Prediction market data is currently available as **Historical** flat files for Kalshi. The per-dataset schemas are transport-agnostic; only encoding and delivery mechanics differ between modes.

## Coverage

| Setting     | Value                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Venue       | Kalshi (`exchange` = `kalshi`)                                                                  |
| Markets     | Every Kalshi market except multivariate combination markets (tickers starting with `KXMVE`)     |
| History     | From 2026-07-15                                                                                 |
| File unit   | One file per market, per UTC day, per dataset                                                   |
| Publication | Daily. A day is published once it is complete, typically by 02:00 UTC on the following day      |

A file exists only when the market has rows in that dataset on that day. A market that did not trade on a day has no `trade` file for it, and a market can have a `bbo` file without an `incremental_book_l2` file.

{% hint style="info" %}
`incremental_book_l2` history is complete from 2026-10-15. Before that date the order book feed was recorded only in part: on some days a share of markets has `bbo` and `trade` files but no `incremental_book_l2` file, and the `bbo` rows of those markets come from the exchange's ticker feed (see `source` in [bbo](bbo.md)). The data catalog in the Stork dashboard shows the current coverage of each dataset.
{% endhint %}

## File format

Files are [Apache Parquet](https://parquet.apache.org/), compressed with Zstandard.

| Columns                              | Parquet type     | Notes                                                                                   |
| ------------------------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `timestamp`, `arrival_timestamp`     | `INT64`          | Nanoseconds since epoch, UTC. Stored as plain integers, not as a Parquet timestamp type |
| `price`, `ask_price`, `bid_price`    | `DECIMAL(6, 4)`  | Decimal mark is `.` (dot)                                                               |
| `amount`, `ask_amount`, `bid_amount` | `DECIMAL(18, 2)` | Amounts can be fractional                                                               |
| `is_snapshot`                        | `BOOLEAN`        |                                                                                         |
| All other columns                    | `STRING`         |                                                                                         |

* **Empty values** are null.
* **Day boundaries** follow `arrival_timestamp`: a day's file holds the rows Stork received from 00:00:00 UTC up to, but not including, 00:00:00 UTC of the next day. The one exception is the opening row of a [bbo](bbo.md) file.
* **Row order** is arrival order (`arrival_timestamp` ascending), so a file reads as one market's day in the order the updates were received. The exchange `timestamp` is not guaranteed to increase from row to row.

## Delivery

Files are downloaded over HTTPS, either from the download center in the [Stork dashboard](https://marketdata.stork.network/dashboard) or with the download API below. Additional delivery options are available on request.

### Free samples

You can try the data before you subscribe. With a free Stork account, open the download center in the [Stork dashboard](https://marketdata.stork.network/dashboard/downloads), search for any Kalshi market and download its files for the sample day.

* **Sample day:** the first of the current month (UTC). Until that day is published, the sample is the first of the previous month.
* **Files:** the same files subscribers get, in every dataset the market has for that day. A market that has no files for the sample day has no sample; the download center suggests some that do.
* **Limit:** 10 files per account per UTC day.

Samples are available in the download center only. The download API and all other days need an active subscription.

### Authentication

Every API request carries an API key, created in the dashboard under **API keys**, and needs an active subscription:

```
Authorization: Bearer YOUR_API_KEY
```

### Endpoints

The base URL is `https://marketdata.stork.network/api/v1/kalshi`.

| Request                                   | Response                                                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `GET /days`                               | The days that are complete, newest first: `{"data": {"days": [{"date": "2026-12-01"}, …]}}`                 |
| `GET /markets/{market}`                   | The days and datasets available for one market, newest first: `{"data": {"market": "…", "days": [{"date": "2026-10-27", "datasets": ["incremental_book_l2", "bbo", "trade"]}, …]}}` |
| `GET /markets/{market}/{date}/{dataset}`  | `302` redirect to the file                                                                                  |

* `{market}` is the Kalshi market ticker, exactly as Kalshi writes it (for example `KXFEDDECISION-26OCT-H0`). `{date}` is a UTC day as `YYYY-MM-DD`. `{dataset}` is one of `incremental_book_l2`, `bbo` or `trade`.
* The redirect points to a signed URL on Google Cloud Storage that is valid for 2 minutes. Follow it straight away (`curl -L`); request the file again to get a fresh URL. The file is saved as `{market}_{date}_{dataset}.parquet`.
* To receive the URL instead of a redirect, send `Accept: application/json`. The response is `{"data": {"market": "…", "date": "…", "dataset": "…", "url": "…", "expires_at": "…", "size": 35919}}`, with `size` in bytes.

### Errors

Errors are JSON: `{"error": "…"}`.

| Status | Meaning                                                                                                   |
| ------ | --------------------------------------------------------------------------------------------------------- |
| `400`  | The market ticker, date or dataset name is malformed                                                      |
| `401`  | The API key is missing or invalid, or the subscription is not active                                      |
| `404`  | Nothing has been delivered for the market, or the market has no rows in that dataset on that day          |

### Examples

```bash
# What exists for the market: days and datasets, newest first
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://marketdata.stork.network/api/v1/kalshi/markets/KXFEDDECISION-26OCT-H0

# Download one market-day (-L follows the redirect to the file)
curl -L -o KXFEDDECISION-26OCT-H0_2026-10-27_trade.parquet \
  -H "Authorization: Bearer YOUR_API_KEY" \
  https://marketdata.stork.network/api/v1/kalshi/markets/KXFEDDECISION-26OCT-H0/2026-10-27/trade
```

```python
# pip install requests pandas pyarrow
import io

import pandas as pd
import requests

API = "https://marketdata.stork.network/api/v1/kalshi"
HEADERS = {"Authorization": "Bearer YOUR_API_KEY"}
MARKET = "KXFEDDECISION-26OCT-H0"


def load(date: str, dataset: str) -> pd.DataFrame:
    """One market-day as a DataFrame. dataset: trade | bbo | incremental_book_l2"""
    r = requests.get(f"{API}/markets/{MARKET}/{date}/{dataset}", headers=HEADERS)
    r.raise_for_status()
    return pd.read_parquet(io.BytesIO(r.content))


df = load("2026-10-27", "trade")
```

## Datasets

| Dataset                                         | API name              | Description                               |
| ----------------------------------------------- | --------------------- | ----------------------------------------- |
| [incremental\_book\_l2](incremental_book_l2.md) | `incremental_book_l2` | Full-depth incremental order book updates |
| [bbo](bbo.md)                                   | `bbo`                 | Best bid and offer                        |
| [trades](trades.md)                             | `trade`               | Individual trades                         |

## Kalshi conventions

* **Only the `yes` outcome is written.** A Kalshi order book holds bids only: a bid for NO at price `q` is the same order as an ask for YES at `1 - q`, and is written that way. Every row has `outcome` = `yes`, and bids and asks are both quoted for YES.
* **Prices** are YES prices in dollars, between 0 and 1. **Amounts** are contracts.
* **Trade side** is the taker's side in YES terms: `buy` means the taker bought YES, `sell` means the taker bought NO.
* **Exchange timestamps** have millisecond precision; they are stored in nanoseconds like every other timestamp.
