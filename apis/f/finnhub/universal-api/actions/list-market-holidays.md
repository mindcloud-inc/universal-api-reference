# Finnhub: List Market Holidays

Retrieves market holidays from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-market-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-market-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "e.g. US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-market-holidays/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchange": "e.g. US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | yes | Exchange code for market holidays, such as US. Example: `e.g. US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "atDate": "2026-05-07T12:00:00.000Z",
        "eventName": "Ava Chen",
        "postMarket": "string",
        "tradingHour": "string"
      },
      "exchange": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.atDate` | date |  |
| `data.eventName` | string |  |
| `data.postMarket` | string |  |
| `data.tradingHour` | string |  |
| `exchange` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/market-holiday` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-market-holidays.md) for the provider-specific parameters and requirements.

