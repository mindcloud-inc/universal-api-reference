# OPN: Delete Transfer

Deletes an existing transfer from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-transfer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-transfer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-transfer/run', {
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
      "amount": 1,
      "created_at": "string",
      "currency": "string",
      "deleted": true,
      "failure_code": "string",
      "failure_message": "string",
      "id": "string",
      "livemode": true,
      "location": "string",
      "merchant_name": "Ava Chen",
      "merchant_uid": "string",
      "object": "string",
      "paid": true,
      "paid_at": "string",
      "recipient": {},
      "sendable": true,
      "sent": true,
      "sent_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created_at` | string |  |
| `currency` | string |  |
| `deleted` | boolean |  |
| `failure_code` | string |  |
| `failure_message` | string |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `merchant_name` | string |  |
| `merchant_uid` | string |  |
| `object` | string |  |
| `paid` | boolean |  |
| `paid_at` | string |  |
| `recipient` | object |  |
| `sendable` | boolean |  |
| `sent` | boolean |  |
| `sent_at` | string |  |

## Native endpoint

Through the native OPN API, this operation is `DELETE /transfers/:id` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-transfer.md) for the provider-specific parameters and requirements.

