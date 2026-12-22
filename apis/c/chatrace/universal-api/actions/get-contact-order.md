# Chatrace: Get Contact Order

Retrieves an order from a Chatrace contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-contact-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatrace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-contact-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-contact-order/run', {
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
      "created_at": "string",
      "currency": "string",
      "id": "string",
      "page_id": 1,
      "status": "string",
      "total": 1,
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `currency` | string |  |
| `id` | string |  |
| `page_id` | number |  |
| `status` | string |  |
| `total` | number |  |
| `user_id` | number |  |

## Native endpoint

Through the native Chatrace API, this operation is `GET /contacts/:contact_id/order/:order_id` (base URL `https://api.chatrace.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-order.md) for the provider-specific parameters and requirements.

