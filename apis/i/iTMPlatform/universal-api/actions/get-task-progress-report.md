# ITM Platform: Get Task Progress Report



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-progress-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-progress-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "taskId": "string",
    "taskProgressId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-progress-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "taskId": "string",
      "taskProgressId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |
| `taskId` | string | yes | The ITM Platform task ID. |
| `taskProgressId` | string | yes | The ITM Platform task progress report ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessmentName": "Ava Chen",
      "assessmentPath": "string",
      "createdBy": "string",
      "projectId": 1,
      "reportDate": "string",
      "taskId": 1,
      "taskName": "Ava Chen",
      "taskProgressId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessmentName` | string |  |
| `assessmentPath` | string |  |
| `createdBy` | string |  |
| `projectId` | number |  |
| `reportDate` | string |  |
| `taskId` | number |  |
| `taskName` | string |  |
| `taskProgressId` | number |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /project/{ProjectId}/task/{TaskId}/progress/{TaskProgressId}` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-progress-report.md) for the provider-specific parameters and requirements.

