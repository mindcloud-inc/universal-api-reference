# Vtiger CRM: Create Purchase Order

Creates a new purchase order in Vtiger CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/create-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vtiger CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/create-purchase-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "element": {
      "qty1": "1",
      "subject": "Stage3 Default Purchase Order",
      "postatus": "New",
      "vendor_id": "11x510",
      "listPrice1": "10",
      "bill_street": "123 Billing St",
      "ship_street": "123 Shipping St",
      "productName1": "Stage3 Default Product Updated",
      "hdnProductId1": "6x509",
      "assigned_user_id": "19x1",
      "totalProductCount": "1"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/create-purchase-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "element": {"qty1":"1","subject":"Stage3 Default Purchase Order","postatus":"New","vendor_id":"11x510","listPrice1":"10","bill_street":"123 Billing St","ship_street":"123 Shipping St","productName1":"Stage3 Default Product Updated","hdnProductId1":"6x509","assigned_user_id":"19x1","totalProductCount":"1"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `element` | string | yes | JSON string for a Purchase Order payload. Include `subject`, `vendor_id`, `postatus`, `assigned_user_id`, `bill_street`, `ship_street`, and numbered line-item keys like `hdnProductId1`, `productName1`, `qty1`, `listPrice1`, `totalProductCount`. Default: `{"qty1":"1","subject":"Stage3 Default Purchase Order","postatus":"New","vendor_id":"11x510","listPrice1":"10","bill_street":"123 Billing St","ship_street":"123 Shipping St","productName1":"Stage3 Default Product Updated","hdnProductId1":"6x509","assigned_user_id":"19x1","totalProductCount":"1"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "label": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Vtiger Purchase Order id. |
| `label` | string | Purchase Order label. |
| `url` | string | Purchase Order URL in Vtiger. |

## Native endpoint

Through the native Vtiger CRM API, this operation is `POST /create?elementType=PurchaseOrder` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-purchase-order.md) for the provider-specific parameters and requirements.

