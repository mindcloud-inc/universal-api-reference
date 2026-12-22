# Microsoft Dynamics 365 BC: Update Sales Orders Lines



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/update-sales-orders-lines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/update-sales-orders-lines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/update-sales-orders-lines/run', {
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
| `companyId` | string | no |  |
| `salesOrderId` | string | no |  |
| `salesOrderLineId` | string | no |  |
| `description` | string | no |  |
| `discountAmount` | number | no |  |
| `discountPercent` | number | no |  |
| `invoiceQuantity` | number | no |  |
| `itemId` | string | no |  |
| `itemVariantId` | string | no |  |
| `lineObjectNumber` | string | no |  |
| `lineType` | string | no |  |
| `locationId` | string | no |  |
| `quantity` | number | no |  |
| `shipmentDate` | string | no |  |
| `shipQuantity` | number | no |  |
| `taxCode` | string | no |  |
| `unitOfMeasureCode` | string | no |  |
| `unitOfMeasureId` | string | no |  |
| `unitPrice` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 BC API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `PATCH v2.0/companies(:companyId)/salesOrders(:salesOrderId)/salesOrderLines(:salesOrderLineId)` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sales-orders-lines.md) for the provider-specific parameters and requirements.

