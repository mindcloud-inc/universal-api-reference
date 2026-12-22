# OPN: Get Linked Account

Retrieves details for a linked Account from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-linked-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-linked-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-linked-account/run', {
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
      "customer_id": "string",
      "expires_at": "string",
      "failure_code": "string",
      "failure_message": "string",
      "id": "string",
      "last_digits": "string",
      "livemode": true,
      "location": "string",
      "metadata": {},
      "object": "string",
      "registered_at": "string",
      "registration_uri": "string",
      "return_uri": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `customer_id` | string |  |
| `expires_at` | string |  |
| `failure_code` | string |  |
| `failure_message` | string |  |
| `id` | string |  |
| `last_digits` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `metadata` | object |  |
| `object` | string |  |
| `registered_at` | string |  |
| `registration_uri` | string |  |
| `return_uri` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native OPN API, this operation is `GET /linked_accounts/:id` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-account.md) for the provider-specific parameters and requirements.

