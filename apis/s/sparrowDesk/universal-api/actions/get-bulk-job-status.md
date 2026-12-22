# SparrowDesk: Get Bulk Job Status

Retrieves bulk job status from SparrowDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-bulk-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparrowDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-bulk-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-bulk-job-status/run', {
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
| `jobId` | string | yes | Bulk job ID returned by Bulk Create Contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactsCreated": 1,
      "contactsFailed": 1,
      "contactsUpdated": 1,
      "failedContacts": [
        {}
      ],
      "status": "string",
      "totalContacts": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactsCreated` | number | Number of contacts created. |
| `contactsFailed` | number | Number of contacts that failed. |
| `contactsUpdated` | number | Number of contacts updated. |
| `failedContacts` | array<object> | Failed contacts with error details. |
| `status` | string | Bulk job status. |
| `totalContacts` | number | Total contacts processed in the job. |

## Native endpoint

Through the native SparrowDesk API, this operation is `GET /bulk/status/{{jobId}}` (base URL `https://api.sparrowdesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-job-status.md) for the provider-specific parameters and requirements.

