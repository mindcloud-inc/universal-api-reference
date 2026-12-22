# Worksection: Get User Schedules



```
POST https://connect.mindcloud.co/v2/universal/apps/worksection/actions/get-user-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worksection `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksection/actions/get-user-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worksection/actions/get-user-schedules/run', {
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
      "department": "string",
      "email": "ava@example.com",
      "group": "string",
      "id": "string",
      "name": "Ava Chen",
      "schedule": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `department` | string |  |
| `email` | string |  |
| `group` | string |  |
| `id` | string |  |
| `name` | string |  |
| `schedule` | object |  |

## Native endpoint

Through the native Worksection API, this operation is `GET /` (base URL `https://min7657.worksection.com/api/admin/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-schedules.md) for the provider-specific parameters and requirements.

