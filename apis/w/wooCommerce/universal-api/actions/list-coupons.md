# WooCommerce: List Coupons

Retrieves coupons from WooCommerce.

```
POST https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/list-coupons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WooCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/list-coupons/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/list-coupons/run', {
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
| `search` | string | no | Limit results to those matching a string. |
| `after` | string | no | Limit response to resources published after a given ISO8601 date. |
| `before` | string | no | Limit response to resources published before a given ISO8601 date. |
| `code` | string | no | Limit result set to resources with a specific code. |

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

Through the native WooCommerce API, this operation is `GET /coupons` (base URL `{{credentials.siteUrl}}/wp-json/wc/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-coupons.md) for the provider-specific parameters and requirements.

