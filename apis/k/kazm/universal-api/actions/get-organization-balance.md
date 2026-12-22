# Kazm: Get Organization Balance

Retrieves the organization balance from Kazm.

```
POST https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-organization-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kazm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-organization-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-organization-balance/run', {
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
      "balance_dollars": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance_dollars` | number | Organization balance in dollars. |

## Native endpoint

Through the native Kazm API, this operation is `GET /organizations/balance` (base URL `https://api.lightningrod.ai/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-balance.md) for the provider-specific parameters and requirements.

