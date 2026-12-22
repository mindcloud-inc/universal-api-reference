# Booqable: List Items

Retrieves item records from Booqable.

```
POST https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Booqable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-items/run', {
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
| `fieldsItems` | string | no | Comma-separated item fields to include instead of the default field set. |
| `include` | string | no | Comma-separated relationships to sideload. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Booqable filters as a JSON object, for example {"archived":{"eq":false}}. |
| `meta` | string | no | Booqable metadata as a JSON object, for example {"total":["count"]}. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "allowShortage": true,
        "archived": true,
        "basePriceInCents": 1,
        "bufferTimeAfter": 1,
        "bufferTimeBefore": 1,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "defaultPurchaseCostInCents": 1,
        "depositInCents": 1,
        "description": "string",
        "discountable": true,
        "extraInformation": "string",
        "groupName": "Ava Chen",
        "hasVariations": true,
        "name": "Ava Chen",
        "photoId": "string",
        "pricePeriod": "string",
        "priceType": "string",
        "productType": "string",
        "properties": {},
        "shortageLimit": 1,
        "showInStore": true,
        "sku": "string",
        "slug": "string",
        "sortingWeight": 1,
        "tagList": [
          "string"
        ],
        "taxable": true,
        "taxCategoryId": "string",
        "trackable": true,
        "trackingType": "string",
        "type": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "variation": true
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
| `attributes.allowShortage` | boolean | Whether shortage is allowed. |
| `attributes.archived` | boolean | Whether the item is archived. |
| `attributes.basePriceInCents` | number | Base price in cents. |
| `attributes.bufferTimeAfter` | number | Post-rental buffer time. |
| `attributes.bufferTimeBefore` | number | Pre-rental buffer time. |
| `attributes.createdAt` | date | When the item was created. |
| `attributes.defaultPurchaseCostInCents` | number | Default purchase cost in cents. |
| `attributes.depositInCents` | number | Deposit in cents. |
| `attributes.description` | string | Full description. |
| `attributes.discountable` | boolean | Whether discounts are allowed. |
| `attributes.extraInformation` | string | Additional information. |
| `attributes.groupName` | string | Parent group name when applicable. |
| `attributes.hasVariations` | boolean | Whether the item has variations. |
| `attributes.name` | string | Item name. |
| `attributes.photoId` | string | Photo ID. |
| `attributes.pricePeriod` | string | Price period. |
| `attributes.priceType` | string | Price type. |
| `attributes.productType` | string | Product type. |
| `attributes.properties` | object | Custom properties. |
| `attributes.shortageLimit` | number | Shortage limit. |
| `attributes.showInStore` | boolean | Whether the item is visible in the store. |
| `attributes.sku` | string | SKU. |
| `attributes.slug` | string | Store slug. |
| `attributes.sortingWeight` | number | Sorting weight. |
| `attributes.tagList` | array<string> | Item tags. |
| `attributes.taxable` | boolean | Whether the item is taxable. |
| `attributes.taxCategoryId` | string | Tax category ID. |
| `attributes.trackable` | boolean | Whether the item is trackable. |
| `attributes.trackingType` | string | Tracking type. |
| `attributes.type` | string | Underlying item subtype. |
| `attributes.updatedAt` | date | When the item was last updated. |
| `attributes.variation` | boolean | Whether the item is a variation. |
| `id` | string | Item ID. |
| `type` | string | Resource type. |

## Native endpoint

Through the native Booqable API, this operation is `GET /items` (base URL `https://{{credentials.companySlug}}.booqable.com/api/4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-items.md) for the provider-specific parameters and requirements.

