# ChartMogul: List Notes and Call Logs

Retrieves notes and call logs from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-notes-and-call-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-notes-and-call-logs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-notes-and-call-logs/run', {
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
      "author": "string",
      "callDuration": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customerUuid": "string",
      "text": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `callDuration` | number |  |
| `createdAt` | date |  |
| `customerUuid` | string |  |
| `text` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /customer_notes` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notes-and-call-logs.md) for the provider-specific parameters and requirements.

