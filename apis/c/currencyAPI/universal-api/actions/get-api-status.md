# CurrencyAPI: Get API Status

Retrieves current API quota status from CurrencyAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CurrencyAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "quotas": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number | CurrencyAPI account identifier |
| `quotas` | object | Quota usage grouped by period |

## Native endpoint

Through the native CurrencyAPI API, this operation is `GET /v3/status` (base URL `https://api.currencyapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-status.md) for the provider-specific parameters and requirements.

