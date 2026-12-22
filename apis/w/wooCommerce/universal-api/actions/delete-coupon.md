# WooCommerce: Delete Coupon

Deletes an existing coupon from WooCommerce.

```
POST https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/delete-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WooCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/delete-coupon/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/delete-coupon/run', {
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
| `force` | boolean | no | Whether to permanently delete the coupon. Defaults to false in WooCommerce. |
| `id` | list<number> | yes | Unique numeric ID of the coupon to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "code": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateCreatedGmt": "2026-05-07T12:00:00.000Z",
      "dateExpires": "2026-05-07T12:00:00.000Z",
      "dateExpiresGmt": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "dateModifiedGmt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "discountType": "string",
      "emailRestrictions": [
        "ava@example.com"
      ],
      "excludedProductCategories": [
        1
      ],
      "excludedProductIds": [
        1
      ],
      "excludeSaleItems": true,
      "freeShipping": true,
      "id": 1,
      "individualUse": true,
      "maximumAmount": "string",
      "metaData": [
        {}
      ],
      "minimumAmount": "string",
      "productCategories": [
        1
      ],
      "productIds": [
        1
      ],
      "status": "string",
      "usageCount": 1,
      "usedBy": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `code` | string |  |
| `dateCreated` | date |  |
| `dateCreatedGmt` | date |  |
| `dateExpires` | date |  |
| `dateExpiresGmt` | date |  |
| `dateModified` | date |  |
| `dateModifiedGmt` | date |  |
| `description` | string |  |
| `discountType` | string |  |
| `emailRestrictions` | array<string> |  |
| `excludedProductCategories` | array<number> |  |
| `excludedProductIds` | array<number> |  |
| `excludeSaleItems` | boolean |  |
| `freeShipping` | boolean |  |
| `id` | number |  |
| `individualUse` | boolean |  |
| `maximumAmount` | string |  |
| `metaData` | array<object> |  |
| `minimumAmount` | string |  |
| `productCategories` | array<number> |  |
| `productIds` | array<number> |  |
| `status` | string |  |
| `usageCount` | number |  |
| `usedBy` | array<string> |  |

## Native endpoint

Through the native WooCommerce API, this operation is `DELETE /coupons/:id` (base URL `{{credentials.siteUrl}}/wp-json/wc/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-coupon.md) for the provider-specific parameters and requirements.

