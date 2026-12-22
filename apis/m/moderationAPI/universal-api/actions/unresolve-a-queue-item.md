# Moderation API: Unresolve A Queue Item

Unresolves a review queue item in Moderation API.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/unresolve-a-queue-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/unresolve-a-queue-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "itemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/unresolve-a-queue-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "itemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The queue ID |
| `itemId` | string | yes | The item ID to unresolve |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `comment` | string | no | Optional reason for unresolving the item |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string",
      "success": true,
      "unresolvedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | New status of the item |
| `success` | boolean |  |
| `unresolvedAt` | string | Timestamp when the item was unresolved |

## Native endpoint

Through the native Moderation API API, this operation is `POST /queue/:id/items/:itemId/unresolve` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unresolve-a-queue-item.md) for the provider-specific parameters and requirements.

