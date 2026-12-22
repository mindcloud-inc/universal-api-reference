# Autype: Get Bulk Render Job Status

Retrieves bulk render job status from Autype.

```
POST https://connect.mindcloud.co/v2/universal/apps/autype/actions/get-bulk-render-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autype `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autype/actions/get-bulk-render-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autype/actions/get-bulk-render-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "bulkJobId": "string",
      "completedAt": "2026-05-07T12:00:00.000Z",
      "completedItems": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "downloadUrl": "https://example.com",
      "error": "string",
      "failedItems": 1,
      "format": "string",
      "status": "string",
      "totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bulkJobId` | string |  |
| `completedAt` | date |  |
| `completedItems` | number |  |
| `createdAt` | date |  |
| `downloadUrl` | string |  |
| `error` | string |  |
| `failedItems` | number |  |
| `format` | string |  |
| `status` | string |  |
| `totalItems` | number |  |

## Native endpoint

Through the native Autype API, this operation is `GET /bulk-render/{bulkJobId}` (base URL `https://api.autype.com/api/v1/dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-render-job-status.md) for the provider-specific parameters and requirements.

