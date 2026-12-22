# EODHD: Get Technical Indicator

Retrieves a technical indicator for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-technical-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-technical-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL.US",
    "function": "sma"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-technical-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL.US",
      "function": "sma"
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
| `function` | string | yes | Technical indicator function, for example sma. Example: `sma`. |
| `period` | number | no | Indicator calculation period. Example: `50`. |
| `from` | date | no | Start date in YYYY-MM-DD format. Example: `2025-01-01`. |
| `to` | date | no | End date in YYYY-MM-DD format. Example: `2025-12-31`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | string | no | Result order, for example d for descending. Example: `d`. |
| `splitadjustedOnly` | boolean | no | Return split-adjusted values only when supported. |
| `filter` | string | no | Optional response filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Indicator date. |
| `value` | number | Technical indicator value. |

## Native endpoint

Through the native EODHD API, this operation is `GET /technical/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-technical-indicator.md) for the provider-specific parameters and requirements.

