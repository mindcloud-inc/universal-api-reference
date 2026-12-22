# Understory: List Ticket Variants

Retrieves ticket variants for an experience in Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-ticket-variants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-ticket-variants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experienceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-ticket-variants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experienceId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experienceId` | string | yes | The unique identifier of the experience. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "add_on_variants": [
            {
              "description": "string",
              "id": "string",
              "name": "Ava Chen",
              "price": {
                "currency": "string",
                "exponent": 1,
                "value": 1
              },
              "vat_amount": {
                "currency": "string",
                "exponent": 1,
                "value": 1
              }
            }
          ],
          "description": "string",
          "id": "string",
          "name": "Ava Chen",
          "price": {
            "currency": "string",
            "exponent": 1,
            "value": 1
          },
          "vat_amount": {
            "currency": "string",
            "exponent": 1,
            "value": 1
          }
        }
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].add_on_variants[].description` | string |  |
| `items[].add_on_variants[].id` | string |  |
| `items[].add_on_variants[].name` | string |  |
| `items[].add_on_variants[].price.currency` | string |  |
| `items[].add_on_variants[].price.exponent` | number |  |
| `items[].add_on_variants[].price.value` | number |  |
| `items[].add_on_variants[].vat_amount.currency` | string |  |
| `items[].add_on_variants[].vat_amount.exponent` | number |  |
| `items[].add_on_variants[].vat_amount.value` | number |  |
| `items[].description` | string |  |
| `items[].id` | string |  |
| `items[].name` | string |  |
| `items[].price.currency` | string |  |
| `items[].price.exponent` | number |  |
| `items[].price.value` | number |  |
| `items[].vat_amount.currency` | string |  |
| `items[].vat_amount.exponent` | number |  |
| `items[].vat_amount.value` | number |  |
| `next` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/experiences/{{experienceId}}/ticket-variants` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ticket-variants.md) for the provider-specific parameters and requirements.

