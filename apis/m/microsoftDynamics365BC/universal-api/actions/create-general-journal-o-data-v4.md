# Microsoft Dynamics 365 BC: Create General Journal ODataV4



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-general-journal-o-data-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-general-journal-o-data-v4/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-general-journal-o-data-v4/run', {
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
| `company` | list | no |  |
| `Description` | string | no |  |
| `Document_Type` | string | no |  |
| `External_Document_No` | string | no |  |
| `Payment_Method_Code` | string | no |  |
| `Account_No` | string | no |  |
| `Amount` | number | no |  |
| `Account_Type` | string | no |  |
| `Line_No` | number | no |  |
| `Journal_Batch_Name` | string | no |  |
| `Journal_Template_Name` | string | no |  |
| `Bal_Account_No` | string | no |  |
| `Bal_Account_Type` | string | no |  |
| `Applies_to_Doc_Type` | string | no |  |
| `Document_No` | string | no |  |
| `Posting_Date` | string | no |  |
| `Applies_to_Doc_No` | string | no |  |
| `Line_Type` | string | no |  |
| `Shortcut_Dimension_1_Code` | string | no |  |
| `Comment` | string | no |  |
| `Gen_Prod_Posting_Group` | string | no |  |
| `Bal_Gen_Prod_Posting_Group` | string | no |  |
| `Shortcut_Dimension_2_Code` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 BC API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudGeneralJournal` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-general-journal-o-data-v4.md) for the provider-specific parameters and requirements.

