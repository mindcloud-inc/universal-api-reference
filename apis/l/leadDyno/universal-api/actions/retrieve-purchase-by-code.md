# LeadDyno: Retrieve Purchase By Code

Retrieves a purchase from LeadDyno by purchase code.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-purchase-by-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-purchase-by-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchase_code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-purchase-by-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchase_code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchase_code` | string | yes | A unique identifier associated with the purchase to retrieve. |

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
      "affiliate": {},
      "cancelled": true,
      "created_at": "string",
      "currency": "string",
      "id": 1,
      "lead": {},
      "plan": {},
      "purchase_amount": "string",
      "purchase_code": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate` | object |  |
| `cancelled` | boolean |  |
| `created_at` | string |  |
| `currency` | string |  |
| `id` | number |  |
| `lead` | object |  |
| `plan` | object |  |
| `purchase_amount` | string |  |
| `purchase_code` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native LeadDyno API, this operation is `GET /purchases/by_purchase_code` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-purchase-by-code.md) for the provider-specific parameters and requirements.

