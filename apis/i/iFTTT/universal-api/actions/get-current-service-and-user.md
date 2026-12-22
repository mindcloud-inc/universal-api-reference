# IFTTT: Get Current Service and User



```
POST https://connect.mindcloud.co/v2/universal/apps/iFTTT/actions/get-current-service-and-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IFTTT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iFTTT/actions/get-current-service-and-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iFTTT/actions/get-current-service-and-user/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native IFTTT API returns.

## Native endpoint

Through the native IFTTT API, this operation is `GET /v2/me` (base URL `https://connect.ifttt.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-service-and-user.md) for the provider-specific parameters and requirements.

