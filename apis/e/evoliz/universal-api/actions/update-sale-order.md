# Evoliz: Update Sale Order

Updates an existing sale order in Evoliz.

```
POST https://connect.mindcloud.co/v2/universal/apps/evoliz/actions/update-sale-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evoliz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evoliz/actions/update-sale-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evoliz/actions/update-sale-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | The Evoliz sale order ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client": {
        "clientid": 1,
        "code": "string",
        "name": "Ava Chen"
      },
      "default_currency": {
        "code": "string",
        "symbol": "string"
      },
      "document_number": "string",
      "documentdate": "2026-05-07T12:00:00.000Z",
      "duedate": "2026-05-07T12:00:00.000Z",
      "file": "string",
      "items": [
        {
          "articleid": 1,
          "designation": "string",
          "itemid": 1,
          "quantity": 1,
          "reference": "string",
          "unit_price_vat_exclude": 1,
          "vat": 1
        }
      ],
      "links": "https://example.com",
      "object": "string",
      "orderid": 1,
      "prices_include_vat": true,
      "status": "string",
      "status_code": 1,
      "status_dates": {
        "create": "2026-05-07T12:00:00.000Z"
      },
      "template": {
        "label": "string",
        "templateid": 1
      },
      "total": {
        "net_to_pay": 1,
        "vat": 1,
        "vat_exclude": 1,
        "vat_include": 1
      },
      "userid": 1,
      "webdoc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client.clientid` | number |  |
| `client.code` | string |  |
| `client.name` | string |  |
| `default_currency.code` | string |  |
| `default_currency.symbol` | string |  |
| `document_number` | string |  |
| `documentdate` | date |  |
| `duedate` | date |  |
| `file` | string |  |
| `items[].articleid` | number |  |
| `items[].designation` | string |  |
| `items[].itemid` | number |  |
| `items[].quantity` | number |  |
| `items[].reference` | string |  |
| `items[].unit_price_vat_exclude` | number |  |
| `items[].vat` | number |  |
| `links` | string |  |
| `object` | string |  |
| `orderid` | number |  |
| `prices_include_vat` | boolean |  |
| `status` | string |  |
| `status_code` | number |  |
| `status_dates.create` | date |  |
| `template.label` | string |  |
| `template.templateid` | number |  |
| `total.net_to_pay` | number |  |
| `total.vat` | number |  |
| `total.vat_exclude` | number |  |
| `total.vat_include` | number |  |
| `userid` | number |  |
| `webdoc` | string |  |

## Native endpoint

Through the native Evoliz API, this operation is `PUT /api/v1/sale-orders/:orderid` (base URL `https://www.evoliz.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sale-order.md) for the provider-specific parameters and requirements.

