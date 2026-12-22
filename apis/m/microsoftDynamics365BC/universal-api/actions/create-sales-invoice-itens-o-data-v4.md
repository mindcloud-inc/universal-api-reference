# Microsoft Dynamics 365 BC: Create Sales Invoice Itens ODataV4



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-sales-invoice-itens-o-data-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-sales-invoice-itens-o-data-v4/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-sales-invoice-itens-o-data-v4/run', {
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
| `company` | list | no |  |
| `Type` | string | no |  |
| `No` | string | no |  |
| `Item_Reference_No` | string | no |  |
| `Description` | string | no |  |
| `Quantity` | number | no |  |
| `Unit_Price` | number | no |  |
| `Tax_Area_Code` | string | no |  |
| `Line_Amount` | number | no |  |
| `Allow_Invoice_Disc` | boolean | no |  |
| `Shortcut_Dimension_1_Code` | string | no |  |
| `Work_Type_Code` | string | no |  |
| `Document_No` | string | no |  |
| `Description_2` | string | no | External ID |
| `Tax_Group_Code` | string | no |  |
| `Shortcut_Dimension_2_Code` | string | no |  |
| `ShortcutDimCode3` | string | no |  |
| `ShortcutDimCode4` | string | no |  |
| `ShortcutDimCode5` | string | no |  |
| `ShortcutDimCode6` | string | no |  |
| `ShortcutDimCode7` | string | no |  |
| `ShortcutDimCode8` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 BC API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoiceSalesLines` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/create-sales-invoice-itens-o-data-v4.md) for the provider-specific parameters and requirements.

