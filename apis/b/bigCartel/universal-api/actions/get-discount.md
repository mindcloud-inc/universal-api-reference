# Big Cartel: Get Discount

Retrieves a discount from Big Cartel.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigCartel/actions/get-discount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Big Cartel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigCartel/actions/get-discount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "discountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigCartel/actions/get-discount/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "discountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | The Big Cartel account ID. |
| `discountId` | string | yes | The Big Cartel discount ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "activeAt": "string",
        "applicationType": "string",
        "code": "string",
        "expirationType": "string",
        "expiresAt": "string",
        "includesFreeShipping": true,
        "name": "Ava Chen",
        "percentDiscount": 1,
        "requirementType": "string",
        "rewardType": "string",
        "useCount": 1
      },
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "relationships": {
        "categories": {
          "data": [
            {}
          ]
        },
        "products": {
          "data": [
            {}
          ]
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.activeAt` | string |  |
| `attributes.applicationType` | string |  |
| `attributes.code` | string |  |
| `attributes.expirationType` | string |  |
| `attributes.expiresAt` | string |  |
| `attributes.includesFreeShipping` | boolean |  |
| `attributes.name` | string |  |
| `attributes.percentDiscount` | number |  |
| `attributes.requirementType` | string |  |
| `attributes.rewardType` | string |  |
| `attributes.useCount` | number |  |
| `id` | string |  |
| `links.self` | string |  |
| `relationships.categories.data` | array<object> |  |
| `relationships.products.data` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Big Cartel API, this operation is `GET /v1/accounts/[:account-id]/discounts/[:discount-id]` (base URL `https://api.bigcartel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-discount.md) for the provider-specific parameters and requirements.

