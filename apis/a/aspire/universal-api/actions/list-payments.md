# Aspire: List Payments



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-payments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-payments/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bankDepositID": 1,
      "billingAddressID": 1,
      "branchID": 1,
      "branchName": "Ava Chen",
      "companyID": 1,
      "companyName": "Ava Chen",
      "contactID": 1,
      "contactName": "Ava Chen",
      "createdByUserID": 1,
      "createdByUserName": "Ava Chen",
      "createdDateTime": "string",
      "creditMemoNumber": 1,
      "divisionID": 1,
      "divisionName": "Ava Chen",
      "electronicPaymentID": 1,
      "emailStatus": "ava@example.com",
      "isExpense": true,
      "lastModifiedByUserID": 1,
      "lastModifiedByUserName": "Ava Chen",
      "lastModifiedDateTime": "string",
      "opportunityID": 1,
      "paymentAllocations": [
        {
          "amount": 1,
          "createdByUserID": 1,
          "createdByUserName": "Ava Chen",
          "createdDateTime": "string",
          "invoiceID": 1,
          "invoiceNumber": 1,
          "paymentAllocationID": 1
        }
      ],
      "paymentAmount": 1,
      "paymentCategoryID": 1,
      "paymentCategoryName": "Ava Chen",
      "paymentDate": "string",
      "paymentID": 1,
      "paymentNote": "string",
      "paymentReference": "string",
      "paymentType": "string",
      "propertyID": 1,
      "saleAmount": 1,
      "taxableAmount": 1,
      "taxAmount": 1,
      "taxJurisdictionID": 1,
      "taxJurisdictionName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bankDepositID` | number |  |
| `billingAddressID` | number |  |
| `branchID` | number |  |
| `branchName` | string |  |
| `companyID` | number |  |
| `companyName` | string |  |
| `contactID` | number |  |
| `contactName` | string |  |
| `createdByUserID` | number |  |
| `createdByUserName` | string |  |
| `createdDateTime` | string |  |
| `creditMemoNumber` | number |  |
| `divisionID` | number |  |
| `divisionName` | string |  |
| `electronicPaymentID` | number |  |
| `emailStatus` | string |  |
| `isExpense` | boolean |  |
| `lastModifiedByUserID` | number |  |
| `lastModifiedByUserName` | string |  |
| `lastModifiedDateTime` | string |  |
| `opportunityID` | number |  |
| `paymentAllocations` | array<object> |  |
| `paymentAllocations[].amount` | number |  |
| `paymentAllocations[].createdByUserID` | number |  |
| `paymentAllocations[].createdByUserName` | string |  |
| `paymentAllocations[].createdDateTime` | string |  |
| `paymentAllocations[].invoiceID` | number |  |
| `paymentAllocations[].invoiceNumber` | number |  |
| `paymentAllocations[].paymentAllocationID` | number |  |
| `paymentAmount` | number |  |
| `paymentCategoryID` | number |  |
| `paymentCategoryName` | string |  |
| `paymentDate` | string |  |
| `paymentID` | number |  |
| `paymentNote` | string |  |
| `paymentReference` | string |  |
| `paymentType` | string |  |
| `propertyID` | number |  |
| `saleAmount` | number |  |
| `taxableAmount` | number |  |
| `taxAmount` | number |  |
| `taxJurisdictionID` | number |  |
| `taxJurisdictionName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Payments` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payments.md) for the provider-specific parameters and requirements.

