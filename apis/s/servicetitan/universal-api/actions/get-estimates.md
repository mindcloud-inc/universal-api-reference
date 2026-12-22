# ServiceTitan: Get Estimates

Retrieve paginated ServiceTitan estimates with project, job, creation and modification date filters, including estimate line items.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-estimates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-estimates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-estimates/run', {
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
| `jobId` | number | no |  |
| `soldById` | number | no |  |
| `soldBefore` | string | no |  |
| `soldAfter` | string | no |  |
| `jobNumber` | string | no |  |
| `projectId` | number | no |  |
| `createdOnOrAfter` | string | no | Return estimates created on or after this UTC date/time (ISO 8601). |
| `createdBefore` | string | no | Return estimates created before this UTC date/time (ISO 8601). |
| `modifiedOnOrAfter` | string | no | Return estimates modified on or after this UTC date/time (ISO 8601). |
| `modifiedBefore` | string | no | Return estimates modified before this UTC date/time (ISO 8601). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "budgetCodeId": 1,
      "businessUnitId": 1,
      "businessUnitName": "Ava Chen",
      "createdById": 1,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "customerId": 1,
      "depositAmount": 1,
      "depositPercent": 1,
      "externalLinks": [
        {
          "name": "https://example.com",
          "url": "https://example.com"
        }
      ],
      "id": 1,
      "isChangeOrder": true,
      "isRecommended": true,
      "items": [
        {
          "budgetCodeId": 1,
          "chargeable": true,
          "createdOn": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "estimateId": 1,
          "id": 1,
          "invoiceItemId": 1,
          "itemGroupName": "Ava Chen",
          "itemGroupRootId": 1,
          "membershipBillingFrequency": "string",
          "membershipDuration": 1,
          "membershipTypeId": 1,
          "modifiedOn": "2026-05-07T12:00:00.000Z",
          "qty": 1,
          "salesTax": 1,
          "sku": {
            "displayName": "Ava Chen",
            "generalLedgerAccountId": 1,
            "generalLedgerAccountName": "Ava Chen",
            "id": 1,
            "modifiedOn": "2026-05-07T12:00:00.000Z",
            "name": "Ava Chen",
            "soldHours": 1,
            "type": "string"
          },
          "skuAccount": "string",
          "total": 1,
          "totalCost": 1,
          "unitCost": 1,
          "unitRate": 1,
          "vendorTaxCost": 1
        }
      ],
      "jobId": 1,
      "jobNumber": "string",
      "locationId": 1,
      "modifiedOn": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "projectId": 1,
      "proposalTagName": "Ava Chen",
      "requireDepositOnSignature": true,
      "reviewStatus": "string",
      "soldBy": 1,
      "soldOn": "2026-05-07T12:00:00.000Z",
      "status": {
        "name": "Ava Chen",
        "value": 1
      },
      "subtotal": 1,
      "summary": "string",
      "tax": 1,
      "vendorTaxCost": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `budgetCodeId` | number |  |
| `businessUnitId` | number |  |
| `businessUnitName` | string |  |
| `createdById` | number |  |
| `createdOn` | date |  |
| `customerId` | number |  |
| `depositAmount` | number |  |
| `depositPercent` | number |  |
| `externalLinks` | array<object> |  |
| `externalLinks[].name` | string |  |
| `externalLinks[].url` | string |  |
| `id` | number |  |
| `isChangeOrder` | boolean |  |
| `isRecommended` | boolean |  |
| `items` | array<object> |  |
| `items[].budgetCodeId` | number |  |
| `items[].chargeable` | boolean |  |
| `items[].createdOn` | date |  |
| `items[].description` | string |  |
| `items[].estimateId` | number |  |
| `items[].id` | number |  |
| `items[].invoiceItemId` | number |  |
| `items[].itemGroupName` | string |  |
| `items[].itemGroupRootId` | number |  |
| `items[].membershipBillingFrequency` | string |  |
| `items[].membershipDuration` | number |  |
| `items[].membershipTypeId` | number |  |
| `items[].modifiedOn` | date |  |
| `items[].qty` | number |  |
| `items[].salesTax` | number |  |
| `items[].sku` | object |  |
| `items[].sku.displayName` | string |  |
| `items[].sku.generalLedgerAccountId` | number |  |
| `items[].sku.generalLedgerAccountName` | string |  |
| `items[].sku.id` | number |  |
| `items[].sku.modifiedOn` | date |  |
| `items[].sku.name` | string |  |
| `items[].sku.soldHours` | number |  |
| `items[].sku.type` | string |  |
| `items[].skuAccount` | string |  |
| `items[].total` | number |  |
| `items[].totalCost` | number |  |
| `items[].unitCost` | number |  |
| `items[].unitRate` | number |  |
| `items[].vendorTaxCost` | number |  |
| `jobId` | number |  |
| `jobNumber` | string |  |
| `locationId` | number |  |
| `modifiedOn` | date |  |
| `name` | string |  |
| `projectId` | number |  |
| `proposalTagName` | string |  |
| `requireDepositOnSignature` | boolean |  |
| `reviewStatus` | string |  |
| `soldBy` | number |  |
| `soldOn` | date |  |
| `status` | object |  |
| `status.name` | string |  |
| `status.value` | number |  |
| `subtotal` | number |  |
| `summary` | string |  |
| `tax` | number |  |
| `vendorTaxCost` | number |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET sales/v2/tenant/{{credentials.tenant}}/estimates` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-estimates.md) for the provider-specific parameters and requirements.

