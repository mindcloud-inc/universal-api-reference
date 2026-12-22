# SmartrMail: Add Subscribers to List

Adds subscribers to a specific SmartrMail list.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/add-subscribers-to-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartrMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/add-subscribers-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "subscribers": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/add-subscribers-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "subscribers": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | The ID of the requested list. |
| `subscribers` | list<object> | yes | Array of subscribers to add to the list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicked_count": 1,
      "complained": true,
      "custom_fields": [
        {}
      ],
      "delivered_count": 1,
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "joined_at": "2026-05-07T12:00:00.000Z",
      "last_name": "Chen",
      "opened_count": 1,
      "phone": "string",
      "subscribed": true,
      "unsubscribed_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicked_count` | number |  |
| `complained` | boolean |  |
| `custom_fields` | array<object> |  |
| `delivered_count` | number |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `joined_at` | date |  |
| `last_name` | string |  |
| `opened_count` | number |  |
| `phone` | string |  |
| `subscribed` | boolean |  |
| `unsubscribed_at` | date |  |

## Native endpoint

Through the native SmartrMail API, this operation is `POST /lists/:list_id/list_subscribers` (base URL `https://go.smartrmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-subscribers-to-list.md) for the provider-specific parameters and requirements.

