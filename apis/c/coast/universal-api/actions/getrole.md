# Coast: Get Role By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/coast/actions/getrole/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coast/actions/getrole/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coast/actions/getrole/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roleId` | string | yes | Coast role ID of the role to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "permissions": {
        "addBankAccountsAndMakePayments": true,
        "approvePolicyExceptionRequests": true,
        "cancelCards": true,
        "createAndEditBills": true,
        "createAndEditPeopleAndVehicles": true,
        "createAndEditPolicies": true,
        "createVirtualCards": true,
        "installAndUninstallIntegrations": true,
        "manageCardAssignments": true,
        "managePolicyAssignments": true,
        "orderPhysicalCards": true,
        "viewAndExportStatements": true,
        "viewAndManageAccount": true,
        "viewCards": true,
        "viewPeopleAndVehicles": true,
        "viewPolicies": true
      },
      "roleType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `permissions.addBankAccountsAndMakePayments` | boolean |  |
| `permissions.approvePolicyExceptionRequests` | boolean |  |
| `permissions.cancelCards` | boolean |  |
| `permissions.createAndEditBills` | boolean |  |
| `permissions.createAndEditPeopleAndVehicles` | boolean |  |
| `permissions.createAndEditPolicies` | boolean |  |
| `permissions.createVirtualCards` | boolean |  |
| `permissions.installAndUninstallIntegrations` | boolean |  |
| `permissions.manageCardAssignments` | boolean |  |
| `permissions.managePolicyAssignments` | boolean |  |
| `permissions.orderPhysicalCards` | boolean |  |
| `permissions.viewAndExportStatements` | boolean |  |
| `permissions.viewAndManageAccount` | boolean |  |
| `permissions.viewCards` | boolean |  |
| `permissions.viewPeopleAndVehicles` | boolean |  |
| `permissions.viewPolicies` | boolean |  |
| `roleType` | string |  |

## Native endpoint

Through the native Coast API, this operation is `GET /v2/roles/:roleId` (base URL `https://public.coastpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/getrole.md) for the provider-specific parameters and requirements.

