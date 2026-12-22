# Campfire: List Entity Access



```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/list-entity-access/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/list-entity-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/list-entity-access/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "created_by": 1,
      "created_by_email": "ava@example.com",
      "entity": 1,
      "entity_name": "Ava Chen",
      "id": 1,
      "user": 1,
      "user_email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `created_by` | number |  |
| `created_by_email` | string |  |
| `entity` | number |  |
| `entity_name` | string |  |
| `id` | number |  |
| `user` | number |  |
| `user_email` | string |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /users/api/entity-access/` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-access.md) for the provider-specific parameters and requirements.

