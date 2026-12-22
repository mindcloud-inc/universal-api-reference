# Ramp: List Transactions



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-transactions/run', {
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
| `accountingFieldSelectionId` | string | no |  |
| `approvalStatus` | string | no |  |
| `awaitingApprovalByUserId` | string | no |  |
| `cardId` | string | no |  |
| `departmentId` | string | no |  |
| `entityId` | string | no |  |
| `fromDate` | string | no |  |
| `hasNoSyncCommits` | boolean | no |  |
| `includeMerchantData` | boolean | no |  |
| `limitId` | string | no |  |
| `locationId` | string | no |  |
| `maxAmount` | number | no |  |
| `merchantId` | string | no |  |
| `minAmount` | number | no |  |
| `orderByAmountAsc` | boolean | no |  |
| `orderByAmountDesc` | boolean | no |  |
| `orderByDateAsc` | boolean | no |  |
| `orderByDateDesc` | boolean | no |  |
| `requiresMemo` | boolean | no |  |
| `skCategoryId` | string | no |  |
| `spendProgramId` | string | no |  |
| `state` | string | no |  |
| `statementId` | string | no |  |
| `syncedAfter` | string | no |  |
| `syncReady` | boolean | no |  |
| `syncStatus` | string | no |  |
| `toDate` | string | no |  |
| `tripId` | string | no |  |
| `userId` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `GET transactions` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-transactions.md) for the provider-specific parameters and requirements.

