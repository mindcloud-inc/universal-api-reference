# Mural: List Open Rooms for Workspace

Finds open rooms in Mural for a workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/mural/actions/list-open-rooms-for-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mural `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mural/actions/list-open-rooms-for-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mural/actions/list-open-rooms-for-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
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
| `workspaceId` | string | yes | Unique identifier of a workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidential": true,
      "createdBy": {},
      "createdOn": 1,
      "description": "string",
      "favorite": true,
      "id": 1,
      "isMember": true,
      "name": "Ava Chen",
      "type": "string",
      "updatedBy": {},
      "updatedOn": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidential` | boolean |  |
| `createdBy` | object |  |
| `createdOn` | number |  |
| `description` | string |  |
| `favorite` | boolean |  |
| `id` | number |  |
| `isMember` | boolean |  |
| `name` | string |  |
| `type` | string |  |
| `updatedBy` | object |  |
| `updatedOn` | number |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Mural API, this operation is `GET /workspaces/:workspaceId/rooms/open` (base URL `https://app.mural.co/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-open-rooms-for-workspace.md) for the provider-specific parameters and requirements.

