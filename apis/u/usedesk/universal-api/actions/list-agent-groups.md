# Usedesk: List Agent Groups

Retrieves a list of agent groups from Usedesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-agent-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Usedesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-agent-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-agent-groups/run', {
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
      "company_id": 1,
      "custom_working_time": 1,
      "deleted": 1,
      "deleted_at": "string",
      "id": 1,
      "name": "Ava Chen",
      "timezone": "string",
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | number |  |
| `custom_working_time` | number |  |
| `deleted` | number |  |
| `deleted_at` | string |  |
| `id` | number |  |
| `name` | string |  |
| `timezone` | string |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Usedesk API, this operation is `POST /groups` (base URL `https://secure.usedesk.com/uapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agent-groups.md) for the provider-specific parameters and requirements.

