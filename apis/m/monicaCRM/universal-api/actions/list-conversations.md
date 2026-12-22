# Monica CRM: List Conversations

Retrieves conversations from Monica CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monica CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-conversations/run', {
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
        "contact_field_type": {
          "id": 1,
          "name": "Ava Chen"
        },
        "contact": {
          "complete_name": "Ava Chen",
          "id": 1
        },
        "created_at": "string",
        "happened_at": "string",
        "id": 1,
        "messages": [
          {}
        ],
        "object": "string",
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
| `data.contact_field_type.id` | number |  |
| `data.contact_field_type.name` | string |  |
| `data.contact.complete_name` | string |  |
| `data.contact.id` | number |  |
| `data.created_at` | string |  |
| `data.happened_at` | string |  |
| `data.id` | number |  |
| `data.messages` | array<object> |  |
| `data.object` | string |  |
| `data.updated_at` | string |  |

## Native endpoint

Through the native Monica CRM API, this operation is `GET /conversations` (base URL `https://app.monicahq.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversations.md) for the provider-specific parameters and requirements.

