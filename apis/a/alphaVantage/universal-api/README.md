# <img src="https://images.mindcloud.co/apps/icons/alpha-vantage_1776181921517.png" alt="Alpha Vantage logo" width="28" height="28"> Alpha Vantage: Universal API

Alpha Vantage provides market data, technical indicators, fundamentals, macroeconomic datasets, news sentiment, analytics, and options data through a REST API for equities, ETFs, mutual funds, forex, crypto, commodities, indexes, and macro indicators.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alphaVantage/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 124
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.alphavantage.co/
- **Vendor API docs:** https://www.alphavantage.co/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Symbols](actions/search-symbols.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/search-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords": "e.g. tesco"
  }
}'
```

## Actions (124)

### Adjusted Daily Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Adjusted Daily Time Series](actions/get-adjusted-daily-time-series.md) | read | Retrieves adjusted daily time series data from Alpha Vantage. |

### Adjusted Monthly Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Adjusted Monthly Time Series](actions/get-adjusted-monthly-time-series.md) | read | Retrieves adjusted monthly time series data from Alpha Vantage. |

### Adjusted Weekly Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Adjusted Weekly Time Series](actions/get-adjusted-weekly-time-series.md) | read | Retrieves adjusted weekly time series data from Alpha Vantage. |

### Adosc Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get ADOSC Indicator](actions/get-adosc-indicator.md) | read | Retrieves ADOSC indicator data from Alpha Vantage. |

### Adx Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get ADX Indicator](actions/get-adx-indicator.md) | read | Retrieves ADX indicator data from Alpha Vantage. |

### Atr Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get ATR Indicator](actions/get-atr-indicator.md) | read | Retrieves ATR indicator data from Alpha Vantage. |

### Balance Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance Sheet](actions/get-balance-sheet.md) | read | Retrieves balance sheet data from Alpha Vantage. |

### Bbands Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get BBANDS Indicator](actions/get-bbands-indicator.md) | read | Retrieves BBANDS indicator data from Alpha Vantage. |

### Brent Oil Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brent Oil Prices](actions/get-brent-oil-prices.md) | read | Retrieves Brent oil price data from Alpha Vantage. |

### Cash Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cash Flow](actions/get-cash-flow.md) | read | Retrieves cash flow data from Alpha Vantage. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Index Catalog](actions/get-index-catalog.md) | read | Retrieves the index catalog from Alpha Vantage. |

### Cci Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get CCI Indicator](actions/get-cci-indicator.md) | read | Retrieves CCI indicator data from Alpha Vantage. |

### Coffee Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coffee Prices](actions/get-coffee-prices.md) | read | Retrieves coffee price data from Alpha Vantage. |

### Company Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Overview](actions/get-company-overview.md) | read | Retrieves company overview data from Alpha Vantage. |

### Consumer Price Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get CPI](actions/get-cpi.md) | read | Retrieves CPI data from Alpha Vantage. |

### Copper Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Copper Prices](actions/get-copper-prices.md) | read | Retrieves copper price data from Alpha Vantage. |

### Corn Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Corn Prices](actions/get-corn-prices.md) | read | Retrieves corn price data from Alpha Vantage. |

### Crypto Daily

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crypto Daily](actions/get-crypto-daily.md) | read | Retrieves crypto daily data from Alpha Vantage. |

### Crypto Intraday

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crypto Intraday](actions/get-crypto-intraday.md) | read | Retrieves crypto intraday data from Alpha Vantage. |

### Crypto Monthly

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crypto Monthly](actions/get-crypto-monthly.md) | read | Retrieves crypto monthly data from Alpha Vantage. |

### Crypto Weekly

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crypto Weekly](actions/get-crypto-weekly.md) | read | Retrieves crypto weekly data from Alpha Vantage. |

### Daily Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Time Series](actions/get-daily-time-series.md) | read | Retrieves daily time series data from Alpha Vantage. |

### Dividends

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dividends](actions/get-dividends.md) | read | Retrieves dividends data from Alpha Vantage. |

### Earnings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Earnings](actions/get-earnings.md) | read | Retrieves earnings data from Alpha Vantage. |

### Earnings Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Earnings Calendar](actions/get-earnings-calendar.md) | read | Retrieves earnings calendar data from Alpha Vantage. |

### Ema Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get EMA Indicator](actions/get-ema-indicator.md) | read | Retrieves EMA indicator data from Alpha Vantage. |

### Etf Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get ETF Profile](actions/get-etf-profile.md) | read | Retrieves ETF profile data from Alpha Vantage. |

### Federal Funds Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Federal Funds Rate](actions/get-federal-funds-rate.md) | read | Retrieves federal funds rate data from Alpha Vantage. |

### Forex Daily

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Daily](actions/get-forex-daily.md) | read | Retrieves forex daily data from Alpha Vantage. |

### Forex Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Exchange Rate](actions/get-forex-exchange-rate.md) | read | Retrieves forex exchange rate data from Alpha Vantage. |

### Forex Intraday

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Intraday](actions/get-forex-intraday.md) | read | Retrieves forex intraday data from Alpha Vantage. |

### Forex Monthly

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Monthly](actions/get-forex-monthly.md) | read | Retrieves forex monthly data from Alpha Vantage. |

### Forex Weekly

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Weekly](actions/get-forex-weekly.md) | read | Retrieves forex weekly data from Alpha Vantage. |

### Global Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Global Quote](actions/get-global-quote.md) | read | Retrieves global quote data from Alpha Vantage. |

### Historical Options

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Options](actions/get-historical-options.md) | read | Retrieves historical options data from Alpha Vantage. |

### Income Statement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Income Statement](actions/get-income-statement.md) | read | Retrieves income statement data from Alpha Vantage. |

### Inflation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inflation](actions/get-inflation.md) | read | Retrieves inflation data from Alpha Vantage. |

### Intraday Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Intraday Time Series](actions/get-intraday-time-series.md) | read | Retrieves intraday time series data from Alpha Vantage. |

### Ipo Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get IPO Calendar](actions/get-ipo-calendar.md) | read | Retrieves IPO calendar data from Alpha Vantage. |

### Listing Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Listing Status](actions/get-listing-status.md) | read | Retrieves listing status data from Alpha Vantage. |

### Macd Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get MACD Indicator](actions/get-macd-indicator.md) | read | Retrieves MACD indicator data from Alpha Vantage. |

### Market Movers

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Gainers Losers](actions/list-top-gainers-losers.md) | read | Retrieves top gainers and losers from Alpha Vantage. |

### Market Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Market Status](actions/get-market-status.md) | read | Retrieves market status data from Alpha Vantage. |

### Mfi Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get MFI Indicator](actions/get-mfi-indicator.md) | read | Retrieves MFI indicator data from Alpha Vantage. |

### Monthly Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Time Series](actions/get-monthly-time-series.md) | read | Retrieves monthly time series data from Alpha Vantage. |

### Natural Gas Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Natural Gas Prices](actions/get-natural-gas-prices.md) | read | Retrieves natural gas price data from Alpha Vantage. |

### News Sentiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get News Sentiment](actions/get-news-sentiment.md) | read | Retrieves news sentiment data from Alpha Vantage. |

### Obv Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get OBV Indicator](actions/get-obv-indicator.md) | read | Retrieves OBV indicator data from Alpha Vantage. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime Bulk Quotes](actions/get-realtime-bulk-quotes.md) | read | Retrieves realtime bulk quote data from Alpha Vantage. |

### Real Gdp

| Action | Operation | Description |
| --- | --- | --- |
| [Get Real GDP](actions/get-real-gdp.md) | read | Retrieves real GDP data from Alpha Vantage. |

### Real Gdp Per Capita

| Action | Operation | Description |
| --- | --- | --- |
| [Get Real GDP Per Capita](actions/get-real-gdp-per-capita.md) | read | Retrieves real GDP per capita data from Alpha Vantage. |

### Realtime Options

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime Options](actions/get-realtime-options.md) | read | Retrieves realtime options data from Alpha Vantage. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get AD Indicator](actions/get-ad-indicator.md) | read | Retrieves AD indicator data from Alpha Vantage. |
| [Get ADXR Indicator](actions/get-adxr-indicator.md) | read | Retrieves ADXR indicator data from Alpha Vantage. |
| [Get All Commodities](actions/get-all-commodities.md) | read | Retrieves all commodities data from Alpha Vantage. |
| [Get Aluminum Prices](actions/get-aluminum-prices.md) | read | Retrieves aluminum price data from Alpha Vantage. |
| [Get Analytics Fixed Window](actions/get-analytics-fixed-window.md) | read | Retrieves analytics fixed window data from Alpha Vantage. |
| [Get Analytics Sliding Window](actions/get-analytics-sliding-window.md) | read | Retrieves analytics sliding window data from Alpha Vantage. |
| [Get APO Indicator](actions/get-apo-indicator.md) | read | Retrieves APO indicator data from Alpha Vantage. |
| [Get AROON Indicator](actions/get-aroon-indicator.md) | read | Retrieves AROON indicator data from Alpha Vantage. |
| [Get AROONOSC Indicator](actions/get-aroonosc-indicator.md) | read | Retrieves AROONOSC indicator data from Alpha Vantage. |
| [Get BOP Indicator](actions/get-bop-indicator.md) | read | Retrieves BOP indicator data from Alpha Vantage. |
| [Get CMO Indicator](actions/get-cmo-indicator.md) | read | Retrieves CMO indicator data from Alpha Vantage. |
| [Get Cotton Prices](actions/get-cotton-prices.md) | read | Retrieves cotton price data from Alpha Vantage. |
| [Get DEMA Indicator](actions/get-dema-indicator.md) | read | Retrieves DEMA indicator data from Alpha Vantage. |
| [Get Durables](actions/get-durables.md) | read | Retrieves durables data from Alpha Vantage. |
| [Get DX Indicator](actions/get-dx-indicator.md) | read | Retrieves DX indicator data from Alpha Vantage. |
| [Get Earnings Call Transcript](actions/get-earnings-call-transcript.md) | read | Retrieves an earnings call transcript from Alpha Vantage. |
| [Get Earnings Estimates](actions/get-earnings-estimates.md) | read | Retrieves earnings estimates data from Alpha Vantage. |
| [Get Gold Silver History](actions/get-gold-silver-history.md) | read | Retrieves gold and silver price history from Alpha Vantage. |
| [Get Gold Silver Spot](actions/get-gold-silver-spot.md) | read | Retrieves gold and silver spot prices from Alpha Vantage. |
| [Get Historical Put Call Ratio](actions/get-historical-put-call-ratio.md) | read | Retrieves historical put call ratio data from Alpha Vantage. |
| [Get Historical Volume Open Interest Ratio](actions/get-historical-volume-open-interest-ratio.md) | read | Retrieves historical volume open interest ratio data from Alpha Vantage. |
| [Get HT_DCPERIOD Indicator](actions/get-htdcperiod-indicator.md) | read | Retrieves HT_DCPERIOD indicator data from Alpha Vantage. |
| [Get HT_DCPHASE Indicator](actions/get-htdcphase-indicator.md) | read | Retrieves HT_DCPHASE indicator data from Alpha Vantage. |
| [Get HT_PHASOR Indicator](actions/get-htphasor-indicator.md) | read | Retrieves HT_PHASOR indicator data from Alpha Vantage. |
| [Get HT_SINE Indicator](actions/get-htsine-indicator.md) | read | Retrieves HT_SINE indicator data from Alpha Vantage. |
| [Get HT_TRENDLINE Indicator](actions/get-httrendline-indicator.md) | read | Retrieves HT_TRENDLINE indicator data from Alpha Vantage. |
| [Get HT_TRENDMODE Indicator](actions/get-httrendmode-indicator.md) | read | Retrieves HT_TRENDMODE indicator data from Alpha Vantage. |
| [Get Index Data](actions/get-index-data.md) | read | Retrieves index time series data from Alpha Vantage. |
| [Get Insider Transactions](actions/get-insider-transactions.md) | read | Retrieves insider transactions data from Alpha Vantage. |
| [Get Institutional Holdings](actions/get-institutional-holdings.md) | read | Retrieves institutional holdings data from Alpha Vantage. |
| [Get KAMA Indicator](actions/get-kama-indicator.md) | read | Retrieves KAMA indicator data from Alpha Vantage. |
| [Get MACDEXT Indicator](actions/get-macdext-indicator.md) | read | Retrieves MACDEXT indicator data from Alpha Vantage. |
| [Get MAMA Indicator](actions/get-mama-indicator.md) | read | Retrieves MAMA indicator data from Alpha Vantage. |
| [Get MIDPOINT Indicator](actions/get-midpoint-indicator.md) | read | Retrieves MIDPOINT indicator data from Alpha Vantage. |
| [Get MIDPRICE Indicator](actions/get-midprice-indicator.md) | read | Retrieves MIDPRICE indicator data from Alpha Vantage. |
| [Get MINUS_DI Indicator](actions/get-minusdi-indicator.md) | read | Retrieves MINUS_DI indicator data from Alpha Vantage. |
| [Get MINUS_DM Indicator](actions/get-minusdm-indicator.md) | read | Retrieves MINUS_DM indicator data from Alpha Vantage. |
| [Get MOM Indicator](actions/get-mom-indicator.md) | read | Retrieves MOM indicator data from Alpha Vantage. |
| [Get NATR Indicator](actions/get-natr-indicator.md) | read | Retrieves NATR indicator data from Alpha Vantage. |
| [Get Nonfarm Payroll](actions/get-nonfarm-payroll.md) | read | Retrieves nonfarm payroll data from Alpha Vantage. |
| [Get PLUS_DI Indicator](actions/get-plusdi-indicator.md) | read | Retrieves PLUS_DI indicator data from Alpha Vantage. |
| [Get PLUS_DM Indicator](actions/get-plusdm-indicator.md) | read | Retrieves PLUS_DM indicator data from Alpha Vantage. |
| [Get PPO Indicator](actions/get-ppo-indicator.md) | read | Retrieves PPO indicator data from Alpha Vantage. |
| [Get Realtime Put Call Ratio](actions/get-realtime-put-call-ratio.md) | read | Retrieves realtime put-call ratio data from Alpha Vantage. |
| [Get Realtime Volume Open Interest Ratio](actions/get-realtime-volume-open-interest-ratio.md) | read | Retrieves realtime volume open interest ratio data from Alpha Vantage. |
| [Get Retail Sales](actions/get-retail-sales.md) | read | Retrieves retail sales data from Alpha Vantage. |
| [Get ROC Indicator](actions/get-roc-indicator.md) | read | Retrieves ROC indicator data from Alpha Vantage. |
| [Get ROCR Indicator](actions/get-rocr-indicator.md) | read | Retrieves ROCR indicator data from Alpha Vantage. |
| [Get SAR Indicator](actions/get-sar-indicator.md) | read | Retrieves SAR indicator data from Alpha Vantage. |
| [Get STOCHF Indicator](actions/get-stochf-indicator.md) | read | Retrieves STOCHF indicator data from Alpha Vantage. |
| [Get Sugar Prices](actions/get-sugar-prices.md) | read | Retrieves sugar price data from Alpha Vantage. |
| [Get T3 Indicator](actions/get-t3-indicator.md) | read | Retrieves T3 indicator data from Alpha Vantage. |
| [Get TEMA Indicator](actions/get-tema-indicator.md) | read | Retrieves TEMA indicator data from Alpha Vantage. |
| [Get TRANGE Indicator](actions/get-trange-indicator.md) | read | Retrieves TRANGE indicator data from Alpha Vantage. |
| [Get TRIMA Indicator](actions/get-trima-indicator.md) | read | Retrieves TRIMA indicator data from Alpha Vantage. |
| [Get TRIX Indicator](actions/get-trix-indicator.md) | read | Retrieves TRIX indicator data from Alpha Vantage. |
| [Get ULTOSC Indicator](actions/get-ultosc-indicator.md) | read | Retrieves ULTOSC indicator data from Alpha Vantage. |
| [Get Unemployment](actions/get-unemployment.md) | read | Retrieves unemployment data from Alpha Vantage. |
| [Get VWAP Indicator](actions/get-vwap-indicator.md) | read | Retrieves VWAP indicator data from Alpha Vantage. |
| [Get Wheat Prices](actions/get-wheat-prices.md) | read | Retrieves wheat price data from Alpha Vantage. |
| [Get WMA Indicator](actions/get-wma-indicator.md) | read | Retrieves WMA indicator data from Alpha Vantage. |

### Rsi Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get RSI Indicator](actions/get-rsi-indicator.md) | read | Retrieves RSI indicator data from Alpha Vantage. |

### Shares Outstanding

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shares Outstanding](actions/get-shares-outstanding.md) | read | Retrieves shares outstanding data from Alpha Vantage. |

### Sma Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMA Indicator](actions/get-sma-indicator.md) | read | Retrieves SMA indicator data from Alpha Vantage. |

### Splits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Splits](actions/get-splits.md) | read | Retrieves splits data from Alpha Vantage. |

### Stoch Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get STOCH Indicator](actions/get-stoch-indicator.md) | read | Retrieves STOCH indicator data from Alpha Vantage. |

### Stochrsi Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get STOCHRSI Indicator](actions/get-stochrsi-indicator.md) | read | Retrieves STOCHRSI indicator data from Alpha Vantage. |

### Symbol Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Symbols](actions/search-symbols.md) | read | Finds symbols in Alpha Vantage by keywords. |

### Treasury Yield

| Action | Operation | Description |
| --- | --- | --- |
| [Get Treasury Yield](actions/get-treasury-yield.md) | read | Retrieves treasury yield data from Alpha Vantage. |

### Weekly Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weekly Time Series](actions/get-weekly-time-series.md) | read | Retrieves weekly time series data from Alpha Vantage. |

### Willr Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get WILLR Indicator](actions/get-willr-indicator.md) | read | Retrieves WILLR indicator data from Alpha Vantage. |

### Wti Oil Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get WTI Oil Prices](actions/get-wti-oil-prices.md) | read | Retrieves WTI oil price data from Alpha Vantage. |

