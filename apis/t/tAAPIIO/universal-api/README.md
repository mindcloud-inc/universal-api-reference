# <img src="https://images.mindcloud.co/apps/icons/t-aapiio_1775875568101.png" alt="TAAPI.IO logo" width="28" height="28"> TAAPI.IO: Universal API

TAAPI.IO provides read-only REST endpoints for real-time and historical technical indicator calculations across crypto, stocks, and ETFs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tAAPIIO/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://taapi.io
- **Vendor API docs:** https://taapi.io/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get RSI](actions/get-rsi.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-rsi/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "binance",
    "symbol": "BTC/USDT",
    "interval": "1h"
  }
}'
```

## Actions (30)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accelerator Oscillator](actions/get-accelerator-oscillator.md) | read | Retrieves Accelerator Oscillator indicator data from TAAPI.IO. |
| [Get Aroon](actions/get-aroon.md) | read | Retrieves Aroon indicator data from TAAPI.IO. |
| [Get Average True Range](actions/get-atr.md) | read | Retrieves Average True Range indicator data from TAAPI.IO. |
| [Get Average Directional Movement Index](actions/get-average-directional-movement-index.md) | read | Retrieves Average Directional Movement Index data from TAAPI.IO. |
| [Get Average Directional Movement Index Rating](actions/get-average-directional-movement-index-rating.md) | read | Retrieves Average Directional Movement Index Rating data from TAAPI.IO. |
| [Get Awesome Oscillator](actions/get-awesome-oscillator.md) | read | Retrieves Awesome Oscillator indicator data from TAAPI.IO. |
| [Get Bollinger Bands](actions/get-bbands.md) | read | Retrieves Bollinger Bands indicator data from TAAPI.IO. |
| [Get Commodity Channel Index](actions/get-cci.md) | read | Retrieves Commodity Channel Index indicator data from TAAPI.IO. |
| [Get Chaikin Money Flow](actions/get-cmf.md) | read | Retrieves Chaikin Money Flow indicator data from TAAPI.IO. |
| [Get Directional Movement Index](actions/get-dmi.md) | read | Retrieves Directional Movement Index indicator data from TAAPI.IO. |
| [Get Exponential Moving Average](actions/get-ema.md) | read | Retrieves Exponential Moving Average indicator data from TAAPI.IO. |
| [Get Hull Moving Average](actions/get-hma.md) | read | Retrieves Hull Moving Average indicator data from TAAPI.IO. |
| [Get Ichimoku Cloud](actions/get-ichimoku.md) | read | Retrieves Ichimoku Cloud indicator data from TAAPI.IO. |
| [Get Moving Average](actions/get-ma.md) | read | Retrieves Moving Average indicator data from TAAPI.IO. |
| [Get MACD](actions/get-macd.md) | read | Retrieves MACD indicator data from TAAPI.IO. |
| [Get Money Flow Index](actions/get-mfi.md) | read | Retrieves Money Flow Index indicator data from TAAPI.IO. |
| [Get Momentum](actions/get-mom.md) | read | Retrieves Momentum indicator data from TAAPI.IO. |
| [Get Pivot Points](actions/get-pivot-points.md) | read | Retrieves Pivot Points indicator data from TAAPI.IO. |
| [Get Parabolic SAR](actions/get-psar.md) | read | Retrieves Parabolic SAR indicator data from TAAPI.IO. |
| [Get Rate of Change](actions/get-roc.md) | read | Retrieves Rate of Change indicator data from TAAPI.IO. |
| [Get RSI](actions/get-rsi.md) | read | Retrieves RSI indicator data from TAAPI.IO. |
| [Get Standard Deviation](actions/get-stddev.md) | read | Retrieves Standard Deviation indicator data from TAAPI.IO. |
| [Get Stochastic](actions/get-stoch.md) | read | Retrieves Stochastic indicator data from TAAPI.IO. |
| [Get StochRSI](actions/get-stoch-rsi.md) | read | Retrieves StochRSI indicator data from TAAPI.IO. |
| [Get Supertrend](actions/get-supertrend.md) | read | Retrieves Supertrend indicator data from TAAPI.IO. |
| [Get TRIX](actions/get-trix.md) | read | Retrieves TRIX indicator data from TAAPI.IO. |
| [Get Ultimate Oscillator](actions/get-ultosc.md) | read | Retrieves Ultimate Oscillator indicator data from TAAPI.IO. |
| [Get VWAP](actions/get-vwap.md) | read | Retrieves VWAP indicator data from TAAPI.IO. |
| [Get Williams %R](actions/get-williams-r.md) | read | Retrieves Williams %R indicator data from TAAPI.IO. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candles](actions/get-candles.md) | read | Retrieves candlestick data for a market from TAAPI.IO. |

