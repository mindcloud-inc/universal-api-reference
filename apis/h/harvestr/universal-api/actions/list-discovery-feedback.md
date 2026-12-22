# Harvestr.io: List Discovery Feedback



```
POST https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discovery-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harvestr.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discovery-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discovery-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier (id or clientId) |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdBefore` | date | no | Filter items created before this date (ISO 8601 format) |
| `createdAfter` | date | no | Filter items created after this date (ISO 8601 format) |
| `updatedBefore` | date | no | Filter items updated before this date (ISO 8601 format) |
| `updatedAfter` | date | no | Filter items updated after this date (ISO 8601 format) |
| `messageId` | string | no | Filter feedback by message ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "discoveryId": "string",
      "id": "string",
      "messageId": "string",
      "score": 1,
      "selections": {
        "clientId": "string",
        "content": "string",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "fullSelection": true,
        "id": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "starred": true,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | string | Client identifier |
| `createdAt` | date | Creation date of the feedback |
| `discoveryId` | string | Identifier of the associated discovery |
| `id` | string | Unique identifier of the feedback |
| `messageId` | string | Identifier of the associated message |
| `score` | number | Score associated with the feedback |
| `selections` | array<object> | List of selections within the feedback |
| `selections.clientId` | string | Client identifier |
| `selections.content` | string | Text content of the selection |
| `selections.createdAt` | date | Creation date of the selection |
| `selections.fullSelection` | boolean | Whether this selection covers the full feedback content |
| `selections.id` | string | Unique identifier of the selection |
| `selections.updatedAt` | date | Last update date of the selection |
| `starred` | boolean | Whether the feedback is starred |
| `updatedAt` | date | Last update date of the feedback |

## Native endpoint

Through the native Harvestr.io API, this operation is `GET /discovery/{id}/feedback` (base URL `https://rest.harvestr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-discovery-feedback.md) for the provider-specific parameters and requirements.

