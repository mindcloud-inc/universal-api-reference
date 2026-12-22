# Rocketadmin: Get Table Row By Primary Key



```
POST https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-table-row-by-primary-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rocketadmin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-table-row-by-primary-key/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/get-table-row-by-primary-key/run', {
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
| `tableName` | string | yes | Rocketadmin table name for the target row. |

## Response

```json
{
  "success": true,
  "data": [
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed` | boolean |  |
| `course_id` | object |  |
| `course_id.id` | string |  |
| `course_id.title` | string |  |
| `enrolled_at` | string |  |
| `id` | string |  |
| `progress` | string |  |
| `user_id` | object |  |
| `user_id.full_name` | string |  |
| `user_id.id` | string |  |

## Native endpoint

Through the native Rocketadmin API, this operation is `GET /table/row/:connectionId` (base URL `https://app.rocketadmin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table-row-by-primary-key.md) for the provider-specific parameters and requirements.

