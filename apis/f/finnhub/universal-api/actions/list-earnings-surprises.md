# Finnhub: List Earnings Surprises

Retrieves earnings surprises from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-earnings-surprises/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-earnings-surprises/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-earnings-surprises/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Optional number of earnings surprise records to return. Example: `e.g. 10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual": 1,
      "estimate": 1,
      "period": "2026-05-07T12:00:00.000Z",
      "quarter": 1,
      "surprise": 1,
      "surprisePercent": 1,
      "symbol": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actual` | number |  |
| `estimate` | number |  |
| `period` | date |  |
| `quarter` | number |  |
| `surprise` | number |  |
| `surprisePercent` | number |  |
| `symbol` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/earnings` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-earnings-surprises.md) for the provider-specific parameters and requirements.

