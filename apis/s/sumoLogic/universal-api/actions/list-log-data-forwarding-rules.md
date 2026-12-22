# Sumo Logic: List Log Data Forwarding Rules

Retrieves S3 data forwarding rules from Sumo Logic.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-data-forwarding-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-data-forwarding-rules/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-data-forwarding-rules/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "bucket": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "destinationId": "string",
      "enabled": true,
      "fileFormat": "string",
      "format": "string",
      "id": "string",
      "indexId": "string",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "modifiedBy": "string",
      "payloadSchema": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket` | string |  |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `destinationId` | string |  |
| `enabled` | boolean |  |
| `fileFormat` | string |  |
| `format` | string |  |
| `id` | string |  |
| `indexId` | string |  |
| `modifiedAt` | date |  |
| `modifiedBy` | string |  |
| `payloadSchema` | string |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v1/logsDataForwarding/rules` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-log-data-forwarding-rules.md) for the provider-specific parameters and requirements.

