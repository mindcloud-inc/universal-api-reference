# Pinghome: Change Uptime Monitor Status

Updates uptime monitor status in Pinghome.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/change-uptime-monitor-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinghome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/change-uptime-monitor-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "enabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/change-uptime-monitor-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "enabled": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique ID of the uptime monitor. |
| `enabled` | boolean | yes | Whether the monitor should be enabled. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pinghome API returns.

## Native endpoint

Through the native Pinghome API, this operation is `PUT /resource-cmd/v1/resource/:id/status` (base URL `https://api.pinghome.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-uptime-monitor-status.md) for the provider-specific parameters and requirements.

