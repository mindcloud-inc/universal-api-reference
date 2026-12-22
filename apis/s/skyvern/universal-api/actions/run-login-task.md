# Skyvern: Run Login Task

Runs a login automation task in Skyvern.

```
POST https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/run-login-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skyvern `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/run-login-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credentialType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/run-login-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credentialType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialId` | string | no | ID of the Skyvern credential to use for login |
| `credentialType` | string | yes | Credential provider to use for the login flow. |
| `url` | string | no | Website URL for the login task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiFallback": true,
      "appUrl": "https://example.com",
      "browserProfileId": "string",
      "browserSessionId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "downloadedFiles": [
        {}
      ],
      "errors": [
        {}
      ],
      "failureReason": "string",
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "maxScreenshotScrolls": 1,
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "output": {},
      "queuedAt": "2026-05-07T12:00:00.000Z",
      "recordingUrl": "https://example.com",
      "runId": "string",
      "runRequest": {},
      "runType": "string",
      "runWith": "string",
      "screenshotUrls": [
        "https://example.com"
      ],
      "scriptRun": {},
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "stepCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiFallback` | boolean | Whether the run can fall back to AI |
| `appUrl` | string | URL to the application UI where the run can be viewed |
| `browserProfileId` | string | ID of the browser profile used for this run |
| `browserSessionId` | string | ID of the persistent browser session used for this run |
| `createdAt` | date | Timestamp when this run was created |
| `downloadedFiles` | array<object> | List of files downloaded during the run |
| `errors` | array<object> | Errors captured for the run |
| `failureReason` | string | Reason for failure if the run failed or terminated |
| `finishedAt` | date | Timestamp when this run finished |
| `maxScreenshotScrolls` | number | Maximum number of screenshot scrolls captured for this run |
| `modifiedAt` | date | Timestamp when this run was last modified |
| `output` | object | Output data from the run, if any |
| `queuedAt` | date | Timestamp when this run was queued |
| `recordingUrl` | string | URL to the recording of the run |
| `runId` | string | Unique identifier for this run |
| `runRequest` | object | Original request parameters used to start this run |
| `runType` | string | Type of run |
| `runWith` | string | Execution mode used for the run |
| `screenshotUrls` | array<string> | List of screenshot URLs |
| `scriptRun` | object | Script run result, when present |
| `startedAt` | date | Timestamp when this run started execution |
| `status` | string | Current status of the run |
| `stepCount` | number | Total number of steps executed in this run |

## Native endpoint

Through the native Skyvern API, this operation is `POST /v1/run/tasks/login` (base URL `https://api.skyvern.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-login-task.md) for the provider-specific parameters and requirements.

