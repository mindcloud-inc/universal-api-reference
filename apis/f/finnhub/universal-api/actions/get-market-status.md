# Finnhub: Get Market Status

Retrieves market status from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-market-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-market-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-market-status/run', {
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
| `exchange` | string | yes | Exchange code for current market status, such as US. Example: `e.g. US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exchange": "string",
      "holiday": "string",
      "isOpen": true,
      "session": "string",
      "t": 1,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exchange` | string |  |
| `holiday` | string |  |
| `isOpen` | boolean |  |
| `session` | string |  |
| `t` | number |  |
| `timezone` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/market-status` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-market-status.md) for the provider-specific parameters and requirements.

