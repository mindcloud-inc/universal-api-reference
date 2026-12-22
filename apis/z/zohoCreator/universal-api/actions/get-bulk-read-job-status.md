# Zoho Creator: Get Bulk Read Job Status

Retrieves the status of a Zoho Creator bulk read job.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/get-bulk-read-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Creator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/get-bulk-read-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountOwnerName": "Ava Chen",
    "appLinkName": "https://example.com",
    "jobId": "string",
    "reportLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/get-bulk-read-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountOwnerName": "Ava Chen",
      "appLinkName": "https://example.com",
      "jobId": "string",
      "reportLinkName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountOwnerName` | string | yes | Zoho Creator account owner name. |
| `appLinkName` | string | yes | Zoho Creator app link name. |
| `jobId` | string | yes | Zoho Creator bulk read job ID. |
| `reportLinkName` | string | yes | Zoho Creator report link name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "details": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Zoho Creator response code. |
| `details` | object | Bulk read job status details and download metadata. |

## Native endpoint

Through the native Zoho Creator API, this operation is `GET /bulk/:account_owner_name/:app_link_name/report/:report_link_name/read/:job_ID` (base URL `https://www.zohoapis.com/creator/v2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-read-job-status.md) for the provider-specific parameters and requirements.

