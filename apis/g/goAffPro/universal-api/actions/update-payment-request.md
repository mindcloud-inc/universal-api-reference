# GoAffPro: Update Payment Request

Updates an affiliate payment request in GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/update-payment-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/update-payment-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "status": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/update-payment-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "status": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Payment request ID. |
| `status` | string | yes | New payment request status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Updated payment request ID. |
| `status` | string | Updated payment request status. |
| `success` | boolean | Whether the payment request update succeeded. |

## Native endpoint

Through the native GoAffPro API, this operation is `PATCH /admin/payments/requests/:id` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-payment-request.md) for the provider-specific parameters and requirements.

