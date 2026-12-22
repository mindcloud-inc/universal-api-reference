# EODHD: List US Real-Time Quotes

Retrieves real-time quotes for US symbols from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-us-real-time-quotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-us-real-time-quotes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-us-real-time-quotes/run', {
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
| `symbol` | string | yes | Representative ticker used with the `ex=US` bulk live quote request. Example: `AAPL.US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "change": 1,
      "change_p": 1,
      "close": 1,
      "code": "string",
      "gmtoffset": 1,
      "high": 1,
      "low": 1,
      "open": 1,
      "previousClose": 1,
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
| `change` | number | Absolute price change. |
| `change_p` | number | Percentage price change. |
| `close` | number | Latest close or price. |
| `code` | string | Instrument code. |
| `gmtoffset` | number | GMT offset in seconds. |
| `high` | number | High price. |
| `low` | number | Low price. |
| `open` | number | Open price. |
| `previousClose` | number | Previous close. |
| `timestamp` | number | Unix timestamp. |
| `volume` | number | Volume. |

## Native endpoint

Through the native EODHD API, this operation is `GET /real-time/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-us-real-time-quotes.md) for the provider-specific parameters and requirements.

