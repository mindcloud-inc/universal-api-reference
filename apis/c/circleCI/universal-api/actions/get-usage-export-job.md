# CircleCI: Get Usage Export Job



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-usage-export-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-usage-export-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "org_id": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-usage-export-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "org_id": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `org_id` | string | yes | The CircleCI organization UUID. Default: `afbcafd1-31ea-4324-bc26-bf5d7e8e3e16`. |
| `usage_export_job_id` | string | no | The usage export job UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrls": [
        "https://example.com"
      ],
      "errorReason": "string",
      "state": "string",
      "usageExportJobId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrls` | array<string> |  |
| `errorReason` | string |  |
| `state` | string |  |
| `usageExportJobId` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /organizations/:org_id/usage_export_job/:usage_export_job_id` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-export-job.md) for the provider-specific parameters and requirements.

