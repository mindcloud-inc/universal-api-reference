# RAYNET CRM: List Products



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-products/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "cost": 1,
      "id": 1,
      "name": "Ava Chen",
      "price": 1,
      "primaryPriceListItem": {
        "id": 1,
        "price": 1,
        "priceList": {
          "currency": "string"
        }
      },
      "rowInfo": {
        "createdAt": "string",
        "updatedAt": "string"
      },
      "taxRate": 1,
      "unit": "string",
      "validFrom": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Product code. |
| `cost` | number | Product cost. |
| `id` | number | Raynet product identifier. |
| `name` | string | Product name. |
| `price` | number | Product base price. |
| `primaryPriceListItem.id` | number | Primary price list item identifier. |
| `primaryPriceListItem.price` | number | Primary price list price. |
| `primaryPriceListItem.priceList.currency` | string | Primary price list currency. |
| `rowInfo.createdAt` | string | Record creation timestamp. |
| `rowInfo.updatedAt` | string | Record update timestamp. |
| `taxRate` | number | Product tax rate. |
| `unit` | string | Product unit. |
| `validFrom` | date | Product validity start date. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET product/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

