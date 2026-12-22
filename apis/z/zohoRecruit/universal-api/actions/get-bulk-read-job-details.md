# Zoho Recruit: Get Bulk Read Job Details

Retrieves bulk read job details from Zoho Recruit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-bulk-read-job-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Recruit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-bulk-read-job-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-bulk-read-job-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The unique ID of the bulk-read job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callback": {},
      "createdBy": {},
      "createdTime": "string",
      "fileType": "string",
      "id": "string",
      "operation": "string",
      "query": {},
      "result": {},
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callback` | object |  |
| `createdBy` | object |  |
| `createdTime` | string |  |
| `fileType` | string |  |
| `id` | string |  |
| `operation` | string |  |
| `query` | object |  |
| `result` | object |  |
| `state` | string |  |

## Native endpoint

Through the native Zoho Recruit API, this operation is `GET https://recruit.zoho.com/recruit/bulk/v2/read/:jobId` (base URL `https://recruit.zoho.com/recruit/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-read-job-details.md) for the provider-specific parameters and requirements.

