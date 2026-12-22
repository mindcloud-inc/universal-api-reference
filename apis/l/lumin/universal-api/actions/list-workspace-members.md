# Lumin: List Workspace Members



```
POST https://connect.mindcloud.co/v2/universal/apps/lumin/actions/list-workspace-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lumin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lumin/actions/list-workspace-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lumin/actions/list-workspace-members/run', {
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
| `page` | number | no | Which page of members to return. Default: `1`. |
| `limit` | number | no | How many members to return. One of 10, 25, or 50. Default: `25`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "email": "ava@example.com",
          "id": "string",
          "joinedAt": 1,
          "lastActiveAt": 1,
          "name": "Ava Chen",
          "role": "string"
        }
      ],
      "limit": 1,
      "page": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].email` | string |  |
| `data[].id` | string |  |
| `data[].joinedAt` | number |  |
| `data[].lastActiveAt` | number |  |
| `data[].name` | string |  |
| `data[].role` | string |  |
| `limit` | number |  |
| `page` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Lumin API, this operation is `GET /workspaces/members` (base URL `https://api.luminpdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workspace-members.md) for the provider-specific parameters and requirements.

