# Qlik: List Space Assignments

Retrieves assignments for a space in Qlik.

```
POST https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-space-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qlik `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-space-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "65b8f2a1f4b0c2d3e4f56789"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-space-assignments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "65b8f2a1f4b0c2d3e4f56789"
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
| `spaceId` | string | yes | Qlik space ID. Example: `65b8f2a1f4b0c2d3e4f56789`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "assigneeId": "string",
          "id": "string",
          "roles": [
            [
              "string"
            ]
          ],
          "spaceId": "string",
          "type": "string"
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
| `data[].assigneeId` | string |  |
| `data[].id` | string |  |
| `data[].roles[]` | array<string> |  |
| `data[].spaceId` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Qlik API, this operation is `GET /api/v1/spaces/:spaceId/assignments` (base URL `https://{{credentials.tenantHost}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-space-assignments.md) for the provider-specific parameters and requirements.

