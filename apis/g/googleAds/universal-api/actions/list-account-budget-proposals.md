# Google Ads: List Account Budget Proposals

Retrieves account budget proposals from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-account-budget-proposals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-account-budget-proposals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT account_budget_proposal.id, account_budget_proposal.status FROM account_budget_proposal LIMIT 50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-account-budget-proposals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT account_budget_proposal.id, account_budget_proposal.status FROM account_budget_proposal LIMIT 50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID that owns the Google Ads resources (without dashes). Example: `1234567890`. |
| `query` | string | yes | GAQL query to list account budget proposal resources. Default: `SELECT account_budget_proposal.id, account_budget_proposal.status, account_budget_proposal.proposed_start_date_time FROM account_budget_proposal ORDER BY account_budget_proposal.id DESC LIMIT 50`. Example: `SELECT account_budget_proposal.id, account_budget_proposal.status FROM account_budget_proposal LIMIT 50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountBudgetProposal": {
        "id": "string",
        "resourceName": "Ava Chen",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountBudgetProposal.id` | string |  |
| `accountBudgetProposal.resourceName` | string |  |
| `accountBudgetProposal.status` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-budget-proposals.md) for the provider-specific parameters and requirements.

