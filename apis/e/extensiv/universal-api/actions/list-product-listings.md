# Extensiv Order Manager: List Product Listings

Retrieves product listings from Extensiv Order Manager.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-product-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv Order Manager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-product-listings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-product-listings/run', {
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
| `active` | boolean | no |  |
| `createdDateFrom` | string | no |  |
| `createdDateTo` | string | no |  |
| `listingId[]` | array<number> | no |  |
| `listingSku[]` | array<string> | no |  |
| `masterSku[]` | array<string> | no |  |
| `modifiedDateFrom` | string | no |  |
| `modifiedDateTo` | string | no |  |
| `productId[]` | array | no |  |
| `salesChannelId` | string | no |  |
| `warehouseId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "listingId": 1,
      "listingSku": "string",
      "masterSku": "string",
      "productId": 1,
      "salesChannelId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the listing is active. |
| `listingId` | number | Product listing identifier. |
| `listingSku` | string | Listing SKU. |
| `masterSku` | string | Master SKU. |
| `productId` | number | Product identifier. |
| `salesChannelId` | number | Sales channel identifier. |

## Native endpoint

Through the native Extensiv Order Manager API, this operation is `GET /v1/listings` (base URL `https://api.skubana.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-listings.md) for the provider-specific parameters and requirements.

