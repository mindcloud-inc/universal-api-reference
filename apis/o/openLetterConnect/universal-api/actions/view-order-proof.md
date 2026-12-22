# Open Letter Connect: View Order Proof

Retrieves an order proof from Open Letter Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/view-order-proof/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Letter Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/view-order-proof/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/view-order-proof/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | no | The existing order ID to generate a proof for. |
| `templateId` | number | no | The template ID to render a proof for. |
| `contactId` | number | no | The contact ID to render in the proof. |
| `returnContactId` | number | no | The return contact ID to use for the proof. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "base64": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.base64` | string |  |
| `message` | string |  |

## Native endpoint

Through the native Open Letter Connect API, this operation is `POST /orders/view-proof` (base URL `https://api.openletterconnect.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-order-proof.md) for the provider-specific parameters and requirements.

