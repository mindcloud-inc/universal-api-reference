# Eventix: Get all ProductGroups with Product Types for this Ticket Type

Retrieves product groups with products for an Eventix ticket type.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-ticket-specific-product-groups-with-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-ticket-specific-product-groups-with-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "ticket-guid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-ticket-specific-product-groups-with-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guid": "ticket-guid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guid` | string | yes | The guid of the Ticket Type. Example: `ticket-guid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "denominator": 1,
      "description": "string",
      "guid": "string",
      "max_bound": 1,
      "members": [
        "string"
      ],
      "min_bound": 1,
      "name": "Ava Chen",
      "numerator": 1,
      "preceded_by": "string",
      "products": [
        {}
      ],
      "ticket_id": "string",
      "uniqueness": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `denominator` | number |  |
| `description` | string |  |
| `guid` | string |  |
| `max_bound` | number |  |
| `members` | array<string> |  |
| `min_bound` | number |  |
| `name` | string |  |
| `numerator` | number |  |
| `preceded_by` | string |  |
| `products` | array<object> |  |
| `ticket_id` | string |  |
| `uniqueness` | number |  |

## Native endpoint

Through the native Eventix API, this operation is `GET /3.0.0/ticket/:guid/groups/products` (base URL `https://api.weeztix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-specific-product-groups-with-products.md) for the provider-specific parameters and requirements.

