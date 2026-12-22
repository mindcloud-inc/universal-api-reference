# LeadDyno: Retrieve Lead Purchases

Retrieves purchases for a specific lead in LeadDyno.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-lead-purchases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-lead-purchases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-lead-purchases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The lead ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include_line_items` | boolean | no | Include detailed line items in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelled": true,
      "currency": "string",
      "id": 1,
      "purchase_amount": "string",
      "purchase_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelled` | boolean |  |
| `currency` | string |  |
| `id` | number |  |
| `purchase_amount` | string |  |
| `purchase_code` | string |  |

## Native endpoint

Through the native LeadDyno API, this operation is `GET /leads/:id/purchases` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-lead-purchases.md) for the provider-specific parameters and requirements.

