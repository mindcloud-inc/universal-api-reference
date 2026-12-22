# Sumo Logic: List Partitions

Retrieves partitions from your Sumo Logic organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-partitions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-partitions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-partitions/run', {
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
| `viewTypes[]` | array<string> | no | Partition view types to retrieve. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analyticsTier": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "dataForwardingId": "string",
      "id": "string",
      "indexType": "string",
      "isActive": true,
      "isCompliant": true,
      "isIncludedInDefaultSearch": true,
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "modifiedBy": "string",
      "name": "Ava Chen",
      "newRetentionPeriod": 1,
      "retentionEffectiveAt": "2026-05-07T12:00:00.000Z",
      "retentionPeriod": 1,
      "routingExpression": "string",
      "totalBytes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analyticsTier` | string |  |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `dataForwardingId` | string |  |
| `id` | string |  |
| `indexType` | string |  |
| `isActive` | boolean |  |
| `isCompliant` | boolean |  |
| `isIncludedInDefaultSearch` | boolean |  |
| `modifiedAt` | date |  |
| `modifiedBy` | string |  |
| `name` | string |  |
| `newRetentionPeriod` | number |  |
| `retentionEffectiveAt` | date |  |
| `retentionPeriod` | number |  |
| `routingExpression` | string |  |
| `totalBytes` | number |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v1/partitions` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-partitions.md) for the provider-specific parameters and requirements.

