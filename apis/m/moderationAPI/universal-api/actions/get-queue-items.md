# Moderation API: Get Queue Items

Retrieves review queue items from Moderation API.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-items/run', {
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
| `id` | string | yes | The queue ID |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSize` | number | no | Number of items per page |
| `pageNumber` | number | no | Page number to fetch |
| `sortField` | string | no |  |
| `sortDirection` | string | no | Sort direction |
| `conversationIds` | string | no |  |
| `labels` | string | no |  |
| `afterDate` | string | no |  |
| `beforeDate` | string | no |  |
| `includeResolved` | string | no |  |
| `authorId` | string | no |  |
| `filteredActionIds` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `pagination` | object |  |

## Native endpoint

Through the native Moderation API API, this operation is `GET /queue/:id/items` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue-items.md) for the provider-specific parameters and requirements.

