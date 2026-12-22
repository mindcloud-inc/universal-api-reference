# Monica CRM: Get Me

Retrieves your user profile from Monica CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monica CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-me/run', {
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
        "account": {
          "id": 1
        },
        "created_at": "string",
        "email": "ava@example.com",
        "first_name": "Ava",
        "id": 1,
        "is_policy_compliant": true,
        "last_name": "Chen",
        "locale": "string",
        "name": "Ava Chen",
        "object": "string",
        "timezone": "string",
        "updated_at": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.account.id` | number |  |
| `data.created_at` | string |  |
| `data.email` | string |  |
| `data.first_name` | string |  |
| `data.id` | number |  |
| `data.is_policy_compliant` | boolean |  |
| `data.last_name` | string |  |
| `data.locale` | string |  |
| `data.name` | string |  |
| `data.object` | string |  |
| `data.timezone` | string |  |
| `data.updated_at` | string |  |

## Native endpoint

Through the native Monica CRM API, this operation is `GET /me` (base URL `https://app.monicahq.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-me.md) for the provider-specific parameters and requirements.

