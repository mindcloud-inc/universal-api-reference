# Customers.ai: List Promoters

Lists active send-to-messenger promoters in Customers.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/customersai/actions/list-promoters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customers.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customersai/actions/list-promoters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customersai/actions/list-promoters/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Customers.ai API returns.

## Native endpoint

Through the native Customers.ai API, this operation is `GET /promoters` (base URL `https://api.mobilemonkey.com/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-promoters.md) for the provider-specific parameters and requirements.

