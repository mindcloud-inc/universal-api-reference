# Unstructured: List Workspace Notification Channels

Retrieves workspace notification channels from Unstructured.

```
POST https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/list-workspace-notification-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unstructured `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/list-workspace-notification-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/list-workspace-notification-channels/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelType` | string | no | Filter by channel type. Default: `webhook`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelType": "string",
      "createdAt": "string",
      "description": "string",
      "enabled": true,
      "eventTypes": [
        [
          "string"
        ]
      ],
      "id": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelType` | string | Notification channel type. |
| `createdAt` | string | Creation timestamp. |
| `description` | string | Notification channel description. |
| `enabled` | boolean | Whether the channel is enabled. |
| `eventTypes[]` | array<string> | Event types delivered to the channel. |
| `id` | string | Notification channel ID. |
| `updatedAt` | string | Last update timestamp. |
| `url` | string | Webhook destination URL. |

## Native endpoint

Through the native Unstructured API, this operation is `GET /notifications/channels` (base URL `https://platform.unstructuredapp.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-notification-channels.md) for the provider-specific parameters and requirements.

