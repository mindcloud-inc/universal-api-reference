# Aspire: List Invoice Batches

Retrieves invoice batches from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-batches/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-batches/run', {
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
      "accountingPeriodID": {},
      "accountingPeriodName": {},
      "createdByUserID": 1,
      "createdByUserName": "Ava Chen",
      "createdDateTime": "string",
      "customerEventDescription": {},
      "customerEventEndDateTime": {},
      "customerEventID": {},
      "customerEventName": {},
      "customerEventStartDateTime": {},
      "customerEventTypeID": {},
      "customerEventTypeName": {},
      "invoiceBatchID": 1,
      "invoiceBatchNumber": 1,
      "invoiceBatchStatus": "string",
      "submitDateTime": "string",
      "submittedByUserID": 1,
      "submittedByUserName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountingPeriodID` | object |  |
| `accountingPeriodName` | object |  |
| `createdByUserID` | number |  |
| `createdByUserName` | string |  |
| `createdDateTime` | string |  |
| `customerEventDescription` | object |  |
| `customerEventEndDateTime` | object |  |
| `customerEventID` | object |  |
| `customerEventName` | object |  |
| `customerEventStartDateTime` | object |  |
| `customerEventTypeID` | object |  |
| `customerEventTypeName` | object |  |
| `invoiceBatchID` | number |  |
| `invoiceBatchNumber` | number |  |
| `invoiceBatchStatus` | string |  |
| `submitDateTime` | string |  |
| `submittedByUserID` | number |  |
| `submittedByUserName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET InvoiceBatches` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoice-batches.md) for the provider-specific parameters and requirements.

