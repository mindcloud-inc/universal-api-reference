# Acumatica: List Project Budgets



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-budgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-budgets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-budgets/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `ProjectID,ProjectTaskID,Type,AccountGroup,OriginalBudgetedAmount,RevisedBudgetedAmount,ActualAmount`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `ProjectID eq 'PROJ0001'`. |
| `custom` | string | no | Comma-separated fields outside the contract in View.Field format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountGroup": {
        "value": "string"
      },
      "actualAmount": {
        "value": 1
      },
      "actualPlusOpenCommittedAmount": {
        "value": 1
      },
      "actualQty": {
        "value": 1
      },
      "autoCompleted": {
        "value": true
      },
      "budgetedCOAmount": {
        "value": 1
      },
      "budgetedCOQty": {
        "value": 1
      },
      "committedCOAmount": {
        "value": 1
      },
      "committedCOQty": {
        "value": 1
      },
      "committedInvoicedAmount": {
        "value": 1
      },
      "committedInvoicedQty": {
        "value": 1
      },
      "committedOpenAmount": {
        "value": 1
      },
      "committedOpenQty": {
        "value": 1
      },
      "committedReceivedQty": {
        "value": 1
      },
      "completed": {
        "value": 1
      },
      "costAtCompletion": {
        "value": 1
      },
      "costToComplete": {
        "value": 1
      },
      "description": {
        "value": "string"
      },
      "draftInvoicesAmount": {
        "value": 1
      },
      "id": "string",
      "inventoryID": {
        "value": "string"
      },
      "lastCostAtCompletion": {
        "value": 1
      },
      "lastCostToComplete": {
        "value": 1
      },
      "lastModifiedDateTime": {
        "value": "string"
      },
      "lastPercentageOfCompletion": {
        "value": 1
      },
      "Links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "note": {
        "value": "string"
      },
      "originalBudgetedAmount": {
        "value": 1
      },
      "originalBudgetedQty": {
        "value": 1
      },
      "originalCommittedAmount": {
        "value": 1
      },
      "originalCommittedQty": {
        "value": 1
      },
      "pendingInvoiceAmount": {
        "value": 1
      },
      "percentageOfCompletion": {
        "value": 1
      },
      "performance": {
        "value": 1
      },
      "projectID": {
        "value": "string"
      },
      "projectTaskID": {
        "value": "string"
      },
      "retainage": {
        "value": 1
      },
      "revenueTask": {
        "value": 1
      },
      "revisedBudgetedAmount": {
        "value": 1
      },
      "revisedBudgetedQty": {
        "value": 1
      },
      "revisedCommittedAmount": {
        "value": 1
      },
      "revisedCommittedQty": {
        "value": 1
      },
      "rowNumber": 1,
      "taxCategory": {
        "value": "string"
      },
      "type": {
        "value": "string"
      },
      "unitRate": {
        "value": 1
      },
      "uom": {
        "value": "string"
      },
      "varianceAmount": {
        "value": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountGroup.value` | string |  |
| `actualAmount.value` | number |  |
| `actualPlusOpenCommittedAmount.value` | number |  |
| `actualQty.value` | number |  |
| `autoCompleted.value` | boolean |  |
| `budgetedCOAmount.value` | number |  |
| `budgetedCOQty.value` | number |  |
| `committedCOAmount.value` | number |  |
| `committedCOQty.value` | number |  |
| `committedInvoicedAmount.value` | number |  |
| `committedInvoicedQty.value` | number |  |
| `committedOpenAmount.value` | number |  |
| `committedOpenQty.value` | number |  |
| `committedReceivedQty.value` | number |  |
| `completed.value` | number |  |
| `costAtCompletion.value` | number |  |
| `costToComplete.value` | number |  |
| `description.value` | string |  |
| `draftInvoicesAmount.value` | number |  |
| `id` | string |  |
| `inventoryID.value` | string |  |
| `lastCostAtCompletion.value` | number |  |
| `lastCostToComplete.value` | number |  |
| `lastModifiedDateTime.value` | string |  |
| `lastPercentageOfCompletion.value` | number |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `note.value` | string |  |
| `originalBudgetedAmount.value` | number |  |
| `originalBudgetedQty.value` | number |  |
| `originalCommittedAmount.value` | number |  |
| `originalCommittedQty.value` | number |  |
| `pendingInvoiceAmount.value` | number |  |
| `percentageOfCompletion.value` | number |  |
| `performance.value` | number |  |
| `projectID.value` | string |  |
| `projectTaskID.value` | string |  |
| `retainage.value` | number |  |
| `revenueTask.value` | number |  |
| `revisedBudgetedAmount.value` | number |  |
| `revisedBudgetedQty.value` | number |  |
| `revisedCommittedAmount.value` | number |  |
| `revisedCommittedQty.value` | number |  |
| `rowNumber` | number |  |
| `taxCategory.value` | string |  |
| `type.value` | string |  |
| `unitRate.value` | number |  |
| `uom.value` | string |  |
| `varianceAmount.value` | number |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/ProjectBudget` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-budgets.md) for the provider-specific parameters and requirements.

