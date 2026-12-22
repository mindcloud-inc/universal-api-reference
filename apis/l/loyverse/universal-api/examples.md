# Loyverse Universal API Examples

These examples use the MindCloud API key and Loyverse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Items

Retrieves item records from the Loyverse catalog.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loyverse/actions/list-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loyverse/actions/list-items/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "items": [
        {
          "categoryId": "string",
          "color": "string",
          "components": [
            {
              "quantity": 1,
              "variantId": "string"
            }
          ],
          "createdAt": "2026-05-07T12:00:00.000Z",
          "deletedAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "form": "string",
          "handle": "string",
          "id": "string",
          "imageUrl": "https://example.com",
          "isComposite": true,
          "itemName": "Ava Chen",
          "modifiersIds": [
            "string"
          ],
          "option1Name": "Ava Chen",
          "option2Name": "Ava Chen",
          "option3Name": "Ava Chen",
          "primarySupplierId": "string",
          "referenceId": "string",
          "soldByWeight": true,
          "taxIds": [
            "string"
          ],
          "trackStock": true,
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "useProduction": true,
          "variants": [
            {
              "barcode": "string",
              "cost": 1,
              "createdAt": "2026-05-07T12:00:00.000Z",
              "defaultPrice": 1,
              "defaultPricingType": "string",
              "deletedAt": "2026-05-07T12:00:00.000Z",
              "itemId": "string",
              "option1Value": "string",
              "option2Value": "string",
              "option3Value": "string",
              "purchaseCost": 1,
              "referenceVariantId": "string",
              "sku": "string",
              "stores": [
                {
                  "availableForSale": true,
                  "lowStock": 1,
                  "optimalStock": 1,
                  "price": 1,
                  "pricingType": "string",
                  "storeId": "string"
                }
              ],
              "updatedAt": "2026-05-07T12:00:00.000Z",
              "variantId": "string"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Items action reference](actions/list-items.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/loyverse/latest/actions/list-items).

## Batch Update Inventory Levels

Updates inventory levels in batch in Loyverse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loyverse/actions/batch-update-inventory-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loyverse/actions/batch-update-inventory-levels/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "inventoryLevels": [
        {
          "inStock": 1,
          "storeId": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "variantId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Batch Update Inventory Levels action reference](actions/batch-update-inventory-levels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/loyverse/latest/actions/batch-update-inventory-levels).
