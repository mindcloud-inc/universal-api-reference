# Shippify: Change Delivery Status

Updates a delivery status in Shippify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/change-delivery-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/change-delivery-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "status": "string",
    "comment": "string",
    "author": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/change-delivery-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "status": "string",
      "comment": "string",
      "author": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Shippify delivery identifier or reference ID whose status should change. |
| `status` | string | yes | New Shippify delivery status. |
| `comment` | string | yes | Comment explaining the delivery status change. |
| `author` | object | yes | Required object describing the operator or actor making the status change. |
| `reasonByCompany[]` | array<object> | no | Optional array of predefined company reasons for the status change. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Shippify result code. |
| `message` | string | Shippify result message. |

## Native endpoint

Through the native Shippify API, this operation is `PATCH /v1/deliveries/:id/status` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-delivery-status.md) for the provider-specific parameters and requirements.

