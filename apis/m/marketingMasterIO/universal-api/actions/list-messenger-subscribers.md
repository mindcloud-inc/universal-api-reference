# Marketing Master IO: List Messenger Subscribers

Retrieves Messenger subscribers from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-messenger-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-messenger-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-messenger-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page_id` | string | no | Filter subscribers by Facebook page ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "first_name": "Ava",
      "full_name": "Ava Chen",
      "gender": "string",
      "is_bot_subscriber": "string",
      "last_interaction_time": "2026-05-07T12:00:00.000Z",
      "last_name": "Chen",
      "locale": "string",
      "page_id": "string",
      "subscribed_at": "2026-05-07T12:00:00.000Z",
      "subscriber_id": "string",
      "tags": "string",
      "timezone": "string",
      "user_data": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `first_name` | string |  |
| `full_name` | string |  |
| `gender` | string |  |
| `is_bot_subscriber` | string |  |
| `last_interaction_time` | date |  |
| `last_name` | string |  |
| `locale` | string |  |
| `page_id` | string |  |
| `subscribed_at` | date |  |
| `subscriber_id` | string |  |
| `tags` | string |  |
| `timezone` | string |  |
| `user_data` | boolean |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/messenger/subscriber` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messenger-subscribers.md) for the provider-specific parameters and requirements.

