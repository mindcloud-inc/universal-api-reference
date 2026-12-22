# Microsoft Dynamics 365: Get Project Contracts



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/get-project-contracts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/get-project-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/get-project-contracts/run', {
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
| `$filter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "context": "string",
        "etag": "string"
      },
      "BankAccount": "string",
      "CentralBankPurposeCode": "string",
      "ContractDate": "string",
      "ContractLines": "string",
      "CustomerRetentionTermId": "string",
      "dataAreaId": "string",
      "DefaultPostingLevel": "string",
      "InvoiceFrequency": "string",
      "InvoicingName": "Ava Chen",
      "ListCodeId": "string",
      "LockContractSalesCurrency": "string",
      "MinimumTimeIncrement": 1,
      "Name": "Ava Chen",
      "NetPrice": "string",
      "PriceGroup": "string",
      "ProgressInvoicing": true,
      "ProjectContractID": "string",
      "PurposeText": "string",
      "RetainagePercent": 1,
      "SalesCurrency": "string",
      "SalesResponsiblePersonnelNumber": "string",
      "SalesTaxGroup": "string",
      "ServiceOnDeliveryAddress": "string",
      "TransactionCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@odata.context` | string |  |
| `@odata.etag` | string |  |
| `BankAccount` | string |  |
| `CentralBankPurposeCode` | string |  |
| `ContractDate` | string |  |
| `ContractLines` | string |  |
| `CustomerRetentionTermId` | string |  |
| `dataAreaId` | string |  |
| `DefaultPostingLevel` | string |  |
| `InvoiceFrequency` | string |  |
| `InvoicingName` | string |  |
| `ListCodeId` | string |  |
| `LockContractSalesCurrency` | string |  |
| `MinimumTimeIncrement` | number |  |
| `Name` | string |  |
| `NetPrice` | string |  |
| `PriceGroup` | string |  |
| `ProgressInvoicing` | boolean |  |
| `ProjectContractID` | string |  |
| `PurposeText` | string |  |
| `RetainagePercent` | number |  |
| `SalesCurrency` | string |  |
| `SalesResponsiblePersonnelNumber` | string |  |
| `SalesTaxGroup` | string |  |
| `ServiceOnDeliveryAddress` | string |  |
| `TransactionCode` | string |  |

## Native endpoint

Through the native Microsoft Dynamics 365 API, this operation is `GET ProjectContracts` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-contracts.md) for the provider-specific parameters and requirements.

