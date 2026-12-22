# ProfitWell: List Retain Unsubscribed Customers

Retrieves Retain unsubscribed customers from ProfitWell.

```
POST https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/list-retain-unsubscribed-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProfitWell `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/list-retain-unsubscribed-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "interventionType": "reactivation"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/list-retain-unsubscribed-customers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "interventionType": "reactivation"
    },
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
| `interventionType` | list | yes | Must be either term_optimization or reactivation. One of: `reactivation`, `term_optimization`. |
| `startDate` | string | no | Get customers who unsubscribed on this date or later. |
| `endDate` | string | no | Get customers who unsubscribed on this date or before. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ProfitWell API returns.

## Native endpoint

Through the native ProfitWell API, this operation is `GET /v2/retain/unsubscribed_customers/:intervention_type/` (base URL `https://api.profitwell.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-retain-unsubscribed-customers.md) for the provider-specific parameters and requirements.

