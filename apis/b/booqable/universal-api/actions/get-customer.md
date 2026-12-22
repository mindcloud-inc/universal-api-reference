# Booqable: Get Customer

Retrieves a customer from Booqable.

```
POST https://connect.mindcloud.co/v2/universal/apps/booqable/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Booqable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/booqable/actions/get-customer/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/booqable/actions/get-customer/run', {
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
| `id` | string | yes | Customer ID. |
| `fieldsCustomers` | string | no | Comma-separated customer fields to include instead of the default field set. |
| `include` | string | no | Comma-separated relationships to sideload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "archived": true,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "depositType": "string",
        "depositValue": 1,
        "discountPercentage": 1,
        "email": "ava@example.com",
        "legalType": "string",
        "name": "Ava Chen",
        "number": 1,
        "orderCount": 1,
        "properties": {},
        "tagList": [
          "string"
        ],
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.archived` | boolean | Whether the customer is archived. |
| `attributes.createdAt` | date | When the customer was created. |
| `attributes.depositType` | string | Default deposit type. |
| `attributes.depositValue` | number | Default deposit value. |
| `attributes.discountPercentage` | number | Default discount percentage. |
| `attributes.email` | string | Customer email address. |
| `attributes.legalType` | string | Customer legal type. |
| `attributes.name` | string | Customer name. |
| `attributes.number` | number | Customer number. |
| `attributes.orderCount` | number | Number of orders. |
| `attributes.properties` | object | Custom properties. |
| `attributes.tagList` | array<string> | Customer tags. |
| `attributes.updatedAt` | date | When the customer was last updated. |
| `id` | string | Customer ID. |
| `type` | string | Resource type. |

## Native endpoint

Through the native Booqable API, this operation is `GET /customers/:id` (base URL `https://{{credentials.companySlug}}.booqable.com/api/4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

