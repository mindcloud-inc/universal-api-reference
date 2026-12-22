# WhautoChat: Update a Webhook

Updates an existing webhook in WhautoChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/update-a-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhautoChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/update-a-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/update-a-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookId` | string | yes | Webhook unique ID |
| `name` | string | no |  |
| `serverUrl` | string | no |  |
| `active` | boolean | no |  |
| `events[]` | array<string> | no |  |
| `createdAt` | string | no |  |
| `updatedAt` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdAt": "string",
      "events": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "serverUrl": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdAt` | string |  |
| `events` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `serverUrl` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native WhautoChat API, this operation is `PUT /v1/webhooks/{webhookId}` (base URL `https://api.whauto.chat`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-webhook.md) for the provider-specific parameters and requirements.

