# Aspire: Create Opportunity

Updates an existing pay code in your Aspire account

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-new-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-new-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "opportunityName": "Ava Chen",
    "opportunityType": "Contract"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-new-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "opportunityName": "Ava Chen",
      "opportunityType": "Contract"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opportunityName` | string | yes |  |
| `opportunityType` | list<string> | yes | One of: `Contract`, `Work Order`. |
| `opportunityStatusID` | list<number> | no |  |
| `templateOpportunityID` | list<number> | no |  |
| `masterOpportunityID` | list<number> | no |  |
| `property` | list<number> | no |  |
| `branchID` | list<number> | no |  |
| `division` | list<number> | no |  |
| `salesTypeID` | list<number> | no |  |
| `leadSourceID` | list<number> | no |  |
| `salesRepID` | list<number> | no |  |
| `operationsMgrID` | list<number> | no |  |
| `startDate` | date | no |  |
| `endDate` | date | no |  |
| `anticipatedCloseDate` | date | no |  |
| `bidDueDate` | date | no |  |
| `renewalDate` | date | no |  |
| `invoiceType` | string | no |  |
| `probability` | number | no |  |
| `estimatedDollars` | number | no |  |
| `budgetedDollars` | number | no |  |
| `customerContractNum` | string | no |  |
| `customerPONum` | string | no |  |
| `opportunityTags` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "opportunityID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `opportunityID` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `POST Opportunities` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-new-opportunity.md) for the provider-specific parameters and requirements.

