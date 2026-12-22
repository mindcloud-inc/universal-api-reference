# Chargeblast: Fetch Order

Retrieves an order from Chargeblast.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargeblast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-order/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-order/run', {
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
| `id` | string | yes | The Chargeblast order ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charge": {},
      "compellingEvidence": {},
      "digitalReceipt": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `charge` | object | The charge details for the requested order. |
| `compellingEvidence` | object | The compelling-evidence assessment for the order. |
| `digitalReceipt` | object | The digital receipt details for the order, when available. |

## Native endpoint

Through the native Chargeblast API, this operation is `GET /api/v2/orders/:id` (base URL `https://api.chargeblast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-order.md) for the provider-specific parameters and requirements.

