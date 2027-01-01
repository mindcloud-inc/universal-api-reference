# Ramp: Update Purchase Order



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderId` | string | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `name` | string | no | Enter a name containing a non-space character. Omit to preserve the current name. Ramp accepts JSON null to clear it. |
| `memo` | string | no | Additional information about the order. |
| `ownerId` | string | no | Ramp UUID of the new owner of the approved order. |
| `spendStartDate` | string | no | First spending date for the order in YYYY-MM-DD format. |
| `spendEndDate` | string | no | Last spending date for the order in YYYY-MM-DD format. |
| `withholdingDefaultRate` | string | no | Enter the default retainage as a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accountingFieldSelections[]` | array<object> | no | Replaces all selections. Include the field external ID and an option external ID or free form text for each entry. Ramp generally supports one vendor field. |
| `accountingFieldSelections[].fieldExternalId` | string | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accountingFieldSelections[].fieldOptionExternalId` | string | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accountingFieldSelections[].freeFormText` | string | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `PATCH purchase-orders/:purchaseOrderId` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-purchase-order.md) for the provider-specific parameters and requirements.

