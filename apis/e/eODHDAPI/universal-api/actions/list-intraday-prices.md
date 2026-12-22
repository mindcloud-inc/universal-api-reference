# EODHD: List Intraday Prices

Retrieves intraday prices for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-intraday-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-intraday-prices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-intraday-prices/run', {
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
| `interval` | string | no | Intraday interval, such as `1m`, `5m`, or `1h`. Example: `5m`. |
| `from` | date | no | Start date/time accepted by EODHD intraday history. Example: `2025-01-01`. |
| `to` | date | no | End date/time accepted by EODHD intraday history. Example: `2025-01-31`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "close": 1,
      "datetime": "string",
      "gmtoffset": 1,
      "high": 1,
      "low": 1,
      "open": 1,
      "timestamp": 1,
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `close` | number | Close price. |
| `datetime` | string | Bar datetime. |
| `gmtoffset` | number | GMT offset in seconds. |
| `high` | number | High price. |
| `low` | number | Low price. |
| `open` | number | Open price. |
| `timestamp` | number | Unix timestamp. |
| `volume` | number | Volume. |

## Native endpoint

Through the native EODHD API, this operation is `GET /intraday/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-intraday-prices.md) for the provider-specific parameters and requirements.

