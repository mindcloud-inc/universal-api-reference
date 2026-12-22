# Zoho Analytics: Get Import Job Details

Retrieves import job details from Zoho Analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/get-import-job-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/get-import-job-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/get-import-job-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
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
| `workspaceId` | string | yes | ID of the workspace that owns the import job. |
| `jobId` | string | yes | ID of the import job to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "expiryTime": "string",
        "jobCode": "string",
        "jobId": "string",
        "jobInfo": {
          "columnDetails": {},
          "importErrors": "string",
          "importSummary": {
            "importOperation": "string",
            "importType": "string",
            "selectedColumnCount": 1,
            "successRowCount": 1,
            "totalColumnCount": 1,
            "totalRowCount": 1,
            "warnings": 1
          }
        },
        "jobStatus": "string"
      },
      "status": "string",
      "summary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.expiryTime` | string |  |
| `data.jobCode` | string |  |
| `data.jobId` | string |  |
| `data.jobInfo.columnDetails` | object |  |
| `data.jobInfo.importErrors` | string |  |
| `data.jobInfo.importSummary.importOperation` | string |  |
| `data.jobInfo.importSummary.importType` | string |  |
| `data.jobInfo.importSummary.selectedColumnCount` | number |  |
| `data.jobInfo.importSummary.successRowCount` | number |  |
| `data.jobInfo.importSummary.totalColumnCount` | number |  |
| `data.jobInfo.importSummary.totalRowCount` | number |  |
| `data.jobInfo.importSummary.warnings` | number |  |
| `data.jobStatus` | string |  |
| `status` | string |  |
| `summary` | string |  |

## Native endpoint

Through the native Zoho Analytics API, this operation is `GET /bulk/workspaces/[:workspace-id]/importjobs/[:job-id]` (base URL `https://analyticsapi.zoho.com/restapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-import-job-details.md) for the provider-specific parameters and requirements.

