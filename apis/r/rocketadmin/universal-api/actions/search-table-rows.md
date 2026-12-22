# Rocketadmin: Search Table Rows



```
POST https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/search-table-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rocketadmin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/search-table-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string",
    "tableName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/search-table-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string",
      "tableName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string | yes | Rocketadmin connection identifier from the path. |
| `tableName` | string | yes | Rocketadmin table name within the selected connection. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "currentPage": 1,
        "lastPage": 1,
        "perPage": 1,
        "total": 1
      },
      "rows": [
        {
          "completed": true,
          "course_id": {
            "id": "string",
            "title": "string"
          },
          "enrolled_at": "string",
          "id": "string",
          "progress": "string",
          "user_id": {
            "full_name": "Ava Chen",
            "id": "string"
          }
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
| `pagination` | object |  |
| `pagination.currentPage` | number |  |
| `pagination.lastPage` | number |  |
| `pagination.perPage` | number |  |
| `pagination.total` | number |  |
| `rows` | array<object> |  |
| `rows[].completed` | boolean |  |
| `rows[].course_id` | object |  |
| `rows[].course_id.id` | string |  |
| `rows[].course_id.title` | string |  |
| `rows[].enrolled_at` | string |  |
| `rows[].id` | string |  |
| `rows[].progress` | string |  |
| `rows[].user_id` | object |  |
| `rows[].user_id.full_name` | string |  |
| `rows[].user_id.id` | string |  |

## Native endpoint

Through the native Rocketadmin API, this operation is `POST /table/rows/find/:connectionId` (base URL `https://app.rocketadmin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-table-rows.md) for the provider-specific parameters and requirements.

