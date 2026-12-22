# Marketing Master IO: Get Messenger Subscriber

Retrieves a Messenger subscriber from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-messenger-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-messenger-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriber_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-messenger-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriber_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriber_id` | string | yes |  |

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
      "user_data": {
        "order": "string"
      }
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
| `user_data.order` | string |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/messenger/subscriber/:subscriber_id` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-messenger-subscriber.md) for the provider-specific parameters and requirements.

