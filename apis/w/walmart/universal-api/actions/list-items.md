# Walmart: List Items

Retrieve all items from a partner’s catalog.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `lifecycleStatus` | list<string> | no | The status of an item in the overall lifecycle. |
| `publishedStatus` | list<string> | no | The status of an item in the submission process. |
| `condition` | list<string> | no | The condition of a product. |
| `availability` | list<string> | no | The availability of a product. |
| `showDuplicateItemInfo` | boolean | no | Indicates whether to include details of duplicate items in the response. Set this parameter to true if you want to receive information on duplicate items. |
| `includeCustomerFavoritesStatus` | boolean | no | Toggle on to include isCustomerFavorite item details in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gtin": "string",
      "lifecycleStatus": "string",
      "mart": "string",
      "price": {
        "amount": 1,
        "currency": "string"
      },
      "productName": "Ava Chen",
      "productType": "string",
      "publishedStatus": "string",
      "shelf": "string",
      "sku": "string",
      "upc": "string",
      "wpid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gtin` | string |  |
| `lifecycleStatus` | string |  |
| `mart` | string |  |
| `price.amount` | number |  |
| `price.currency` | string |  |
| `productName` | string |  |
| `productType` | string |  |
| `publishedStatus` | string |  |
| `shelf` | string |  |
| `sku` | string |  |
| `upc` | string |  |
| `wpid` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/items` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-items.md) for the provider-specific parameters and requirements.

