# SAP ERP (S/4HANA): List Supplier Purchasing Organizations

Retrieves supplier purchasing organizations from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-supplier-purchasing-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-supplier-purchasing-organizations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-supplier-purchasing-organizations/run', {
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
| `top` | number | no | Maximum number of supplier purchasing organizations to return. Default: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | number | no | Number of supplier purchasing organizations to skip before returning results. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paymentTerms": "string",
      "purchaseOrderCurrency": "string",
      "purchasingGroup": "string",
      "purchasingIsBlockedForSupplier": true,
      "purchasingOrganization": "string",
      "supplier": "string",
      "supplierAccountGroup": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paymentTerms` | string | Payment terms. |
| `purchaseOrderCurrency` | string | Purchase order currency. |
| `purchasingGroup` | string | Purchasing group. |
| `purchasingIsBlockedForSupplier` | boolean | Whether purchasing is blocked for the supplier in this purchasing organization. |
| `purchasingOrganization` | string | Purchasing organization. |
| `supplier` | string | Supplier identifier. |
| `supplierAccountGroup` | string | Supplier account group. |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_SupplierPurchasingOrg` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-supplier-purchasing-organizations.md) for the provider-specific parameters and requirements.

