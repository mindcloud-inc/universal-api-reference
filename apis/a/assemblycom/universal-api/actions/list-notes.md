# Assembly.com: List Notes

Retrieves notes from Assembly.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Assembly.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `entityId` | string | no | Only return notes for the entity specified by this ID. |
| `entityType` | string | no | Only return notes that have an entity type matching this value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "content": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "creatorId": "string",
          "entityId": "string",
          "entityType": "string",
          "id": "string",
          "object": "string",
          "title": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].content` | string |  |
| `data[].createdAt` | date |  |
| `data[].creatorId` | string |  |
| `data[].entityId` | string |  |
| `data[].entityType` | string |  |
| `data[].id` | string |  |
| `data[].object` | string |  |
| `data[].title` | string |  |
| `data[].updatedAt` | date |  |

## Native endpoint

Through the native Assembly.com API, this operation is `GET /notes` (base URL `https://api.assembly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

