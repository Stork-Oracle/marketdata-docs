# Stork Market Data

Stork provides normalized, tick-level market data collected from exchanges' real-time feeds. This documentation describes the schema of every dataset we deliver and how the data is delivered.

## Data products

* [**Prediction Markets**](stork-market-data/prediction-markets/): order book updates, best bid and offer, and trades for Kalshi markets.

## Delivery at a glance

| Mode       | Format                                                             | Transport                                                  | Availability |
| ---------- | ------------------------------------------------------------------ | ---------------------------------------------------------- | ------------ |
| Historical | Parquet flat files: one file per market, per UTC day, per dataset  | HTTPS download API; download center in the Stork dashboard | Available    |

See [Prediction Markets](stork-market-data/prediction-markets/) for the file format and the download API.

You can download [free samples](stork-market-data/prediction-markets/#free-samples) before you subscribe.

Additional delivery options are available with Stork’s Enterprise Plan. Contact [sales@stork.network](mailto:sales@stork.network) to learn more.
