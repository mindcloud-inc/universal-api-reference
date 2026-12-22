# Vadootv: Get themes

Retrieves available caption themes from Vadootv.

```
POST https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-themes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vadootv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-themes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-themes/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vadootv API returns.

## Native endpoint

Through the native Vadootv API, this operation is `GET /api/get_themes` (base URL `https://aiapi.vadoo.tv`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-themes.md) for the provider-specific parameters and requirements.

