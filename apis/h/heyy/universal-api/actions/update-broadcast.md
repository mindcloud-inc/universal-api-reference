# Heyy: Update Broadcast

Updates an existing broadcast in a Heyy channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyy/actions/update-broadcast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Heyy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyy/actions/update-broadcast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": "string",
    "channelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyy/actions/update-broadcast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcastId": "string",
      "channelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcastId` | string | yes | The Heyy broadcast ID. |
| `channelId` | string | yes | The Heyy channel ID. |
| `isReoccurring` | boolean | no | Whether the broadcast is recurring. |
| `isScheduled` | boolean | no | Whether the broadcast is scheduled. |
| `name` | string | no | Broadcast name. |
| `recurrenceRules[]` | array<string> | no | Optional recurrence rules. |
| `scheduledAt` | string | no | Scheduled send time in ISO 8601 format. |
| `workflowId` | string | no | The Heyy workflow ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelId` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `name` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `workflowId` | string |  |

## Native endpoint

Through the native Heyy API, this operation is `PUT /[:channelId]/broadcasts/:broadcastId` (base URL `https://api.heyy.io/api/v2.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-broadcast.md) for the provider-specific parameters and requirements.

