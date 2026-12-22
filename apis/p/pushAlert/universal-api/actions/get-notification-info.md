# PushAlert: Get Notification Info



```
POST https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-notification-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PushAlert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-notification-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-notification-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | PushAlert notification ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attempted": "string",
      "clicked": "string",
      "ctr": "string",
      "delivered": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attempted` | string | Total subscribers attempted as returned by PushAlert. |
| `clicked` | string | Total clicks as returned by PushAlert. |
| `ctr` | string | Click-through rate as returned by PushAlert. |
| `delivered` | string | Total notifications delivered as returned by PushAlert. |
| `success` | boolean | Whether the notification stats request succeeded. |

## Native endpoint

Through the native PushAlert API, this operation is `GET /rest/v2/web-push/info/:id` (base URL `https://api.pushalert.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notification-info.md) for the provider-specific parameters and requirements.

