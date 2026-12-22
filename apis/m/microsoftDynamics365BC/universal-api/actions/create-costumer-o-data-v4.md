# Microsoft Dynamics 365 BC: Create Costumer ODataV4



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-costumer-o-data-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-costumer-o-data-v4/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-costumer-o-data-v4/run', {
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
| `County` | string | no |  |
| `Post_Code` | string | no |  |
| `Country_Region_Code` | string | no |  |
| `Search_Name` | string | no |  |
| `city` | string | no |  |
| `Salesperson_Code` | string | no |  |
| `Gen_Bus_Posting_Group` | string | no |  |
| `Customer_Posting_Group` | string | no |  |
| `Payment_Terms_Code` | string | no |  |
| `No` | string | no |  |
| `Tax_Area_Code` | string | no |  |
| `Tax_Liable` | boolean | no |  |
| `Copy_Sell_to_Addr_to_Qte_From` | string | no |  |
| `Address` | string | no |  |
| `companyId` | list | no |  |
| `E_Mail` | string | no |  |
| `Name` | string | no |  |
| `Phone_No` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 BC API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/MindcloudCustomerCard` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-costumer-o-data-v4.md) for the provider-specific parameters and requirements.

