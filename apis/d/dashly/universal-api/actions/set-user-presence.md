# Dashly: Set User Presence

Sends a heartbeat signal for a Dashly user.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashly/actions/set-user-presence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dashly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashly/actions/set-user-presence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "presence": "online"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashly/actions/set-user-presence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "presence": "online"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `presence` | string | yes | Default: `online`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currentPage` | string | no |  |
| `currentUrl` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dashly API returns.

## Native endpoint

Through the native Dashly API, this operation is `POST users/:id/setpresence` (base URL `https://api.dashly.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-user-presence.md) for the provider-specific parameters and requirements.

