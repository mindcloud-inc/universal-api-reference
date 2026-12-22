# Postman: List Workspaces

Retrieves all accessible workspaces from Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-workspaces/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "workspaces": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "name": "Ava Chen",
          "type": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "visibility": "string"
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
| `workspaces[].createdAt` | date |  |
| `workspaces[].id` | string |  |
| `workspaces[].name` | string |  |
| `workspaces[].type` | string |  |
| `workspaces[].updatedAt` | date |  |
| `workspaces[].visibility` | string |  |

## Native endpoint

Through the native Postman API, this operation is `GET /workspaces` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

