# OPN: Delete Link

Deletes an existing link from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/delete-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The link ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "charges": {},
      "created_at": "string",
      "currency": "string",
      "deleted": true,
      "deleted_at": "string",
      "description": "string",
      "id": "string",
      "livemode": true,
      "location": "string",
      "merchant_name": "Ava Chen",
      "merchant_uid": "string",
      "multiple": true,
      "object": "string",
      "payment_uri": "string",
      "title": "string",
      "used": true,
      "used_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `charges` | object |  |
| `created_at` | string |  |
| `currency` | string |  |
| `deleted` | boolean |  |
| `deleted_at` | string |  |
| `description` | string |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `merchant_name` | string |  |
| `merchant_uid` | string |  |
| `multiple` | boolean |  |
| `object` | string |  |
| `payment_uri` | string |  |
| `title` | string |  |
| `used` | boolean |  |
| `used_at` | string |  |

## Native endpoint

Through the native OPN API, this operation is `DELETE /links/:id` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-link.md) for the provider-specific parameters and requirements.

