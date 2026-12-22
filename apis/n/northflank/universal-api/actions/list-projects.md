# Northflank: List projects

Retrieves projects for the authenticated Northflank account.

```
POST https://connect.mindcloud.co/v2/universal/apps/northflank/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Northflank `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/northflank/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/northflank/actions/list-projects/run', {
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
      "data": {
        "projects": [
          {
            "description": "string",
            "id": "string",
            "name": "Ava Chen"
          }
        ]
      },
      "pagination": {
        "count": 1,
        "cursor": "string",
        "hasNextPage": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.projects` | array<object> | List of projects returned by the Northflank API. |
| `data.projects[].description` | string | Project description. |
| `data.projects[].id` | string | Project identifier. |
| `data.projects[].name` | string | Project name. |
| `pagination.count` | number | Number of returned results. |
| `pagination.cursor` | string | Cursor for the next page. |
| `pagination.hasNextPage` | boolean | Whether another page is available. |

## Native endpoint

Through the native Northflank API, this operation is `GET /projects` (base URL `https://api.northflank.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

