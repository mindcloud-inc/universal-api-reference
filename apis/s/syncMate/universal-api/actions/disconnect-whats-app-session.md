# SyncMate: Disconnect WhatsApp Session



```
POST https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/disconnect-whats-app-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SyncMate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/disconnect-whats-app-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/disconnect-whats-app-session/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SyncMate API returns.

## Native endpoint

Through the native SyncMate API, this operation is `POST /api/wapushplus/disconnect` (base URL `https://app.assistro.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/disconnect-whats-app-session.md) for the provider-specific parameters and requirements.

