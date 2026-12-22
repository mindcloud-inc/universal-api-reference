# Timeular: List Folders

Retrieves folders from your Timeular workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-folders/run', {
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
      "folders": [
        {
          "id": "string",
          "members": [
            {
              "accessLevel": "string",
              "email": "ava@example.com",
              "id": "string",
              "name": "Ava Chen"
            }
          ],
          "name": "Ava Chen",
          "retiredMembers": [
            {
              "id": "string",
              "name": "Ava Chen"
            }
          ],
          "status": "string"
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
| `folders[].id` | string |  |
| `folders[].members[].accessLevel` | string |  |
| `folders[].members[].email` | string |  |
| `folders[].members[].id` | string |  |
| `folders[].members[].name` | string |  |
| `folders[].name` | string |  |
| `folders[].retiredMembers[].id` | string |  |
| `folders[].retiredMembers[].name` | string |  |
| `folders[].status` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `GET /api/v4/folders` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-folders.md) for the provider-specific parameters and requirements.

