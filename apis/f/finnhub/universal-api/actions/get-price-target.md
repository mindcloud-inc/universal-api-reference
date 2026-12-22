# Finnhub: Get Price Target

Retrieves a price target from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-price-target/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-price-target/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-price-target/run', {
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
| `symbol` | string | yes | Company symbol, such as AAPL. Example: `e.g. AAPL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "symbol": "string",
      "targetHigh": 1,
      "targetLow": 1,
      "targetMean": 1,
      "targetMedian": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastUpdated` | date |  |
| `symbol` | string |  |
| `targetHigh` | number |  |
| `targetLow` | number |  |
| `targetMean` | number |  |
| `targetMedian` | number |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/price-target` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-price-target.md) for the provider-specific parameters and requirements.

