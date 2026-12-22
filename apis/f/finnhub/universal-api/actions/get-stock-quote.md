# Finnhub: Get Stock Quote

Retrieves a stock quote from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-stock-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-stock-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "e.g. AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-stock-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "e.g. AAPL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | Company symbol for the quote, such as AAPL. Example: `e.g. AAPL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "c": 1,
      "d": 1,
      "dp": 1,
      "h": 1,
      "l": 1,
      "o": 1,
      "pc": 1,
      "t": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `c` | number | Current price. |
| `d` | number | Price change. |
| `dp` | number | Percent change. |
| `h` | number | High price of the day. |
| `l` | number | Low price of the day. |
| `o` | number | Open price of the day. |
| `pc` | number | Previous close price. |
| `t` | number | Unix timestamp. |

## Native endpoint

Through the native Finnhub API, this operation is `GET /quote` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stock-quote.md) for the provider-specific parameters and requirements.

