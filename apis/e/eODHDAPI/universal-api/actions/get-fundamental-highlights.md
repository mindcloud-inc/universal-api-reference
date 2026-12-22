# EODHD: Get Fundamental Highlights

Retrieves fundamental highlights for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-fundamental-highlights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-fundamental-highlights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL.US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-fundamental-highlights/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL.US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | EODHD ticker in `{symbol}.{exchange}` format, such as `AAPL.US`. Example: `AAPL.US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BookValue": 1,
      "DilutedEpsTTM": 1,
      "DividendShare": 1,
      "DividendYield": 1,
      "EarningsShare": 1,
      "EBITDA": 1,
      "GrossProfitTTM": 1,
      "MarketCapitalization": 1,
      "PEGRatio": 1,
      "PERatio": 1,
      "RevenueTTM": 1,
      "WallStreetTargetPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BookValue` | number | Book value. |
| `DilutedEpsTTM` | number | Trailing twelve-month diluted EPS. |
| `DividendShare` | number | Dividend per share. |
| `DividendYield` | number | Dividend yield. |
| `EarningsShare` | number | Earnings per share. |
| `EBITDA` | number | EBITDA. |
| `GrossProfitTTM` | number | Trailing twelve-month gross profit. |
| `MarketCapitalization` | number | Market capitalization. |
| `PEGRatio` | number | PEG ratio. |
| `PERatio` | number | Price-to-earnings ratio. |
| `RevenueTTM` | number | Trailing twelve-month revenue. |
| `WallStreetTargetPrice` | number | Wall Street target price. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fundamental-highlights.md) for the provider-specific parameters and requirements.

