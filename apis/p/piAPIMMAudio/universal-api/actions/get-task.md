# PiAPI/MMAudio: Get Task

Retrieves an MMAudio task from PiAPI/MMAudio.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIMMAudio/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/MMAudio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIMMAudio/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "task identifier returned by Generate Audio"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIMMAudio/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "task identifier returned by Generate Audio"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The PiAPI task_id returned when you create the MMAudio task. Example: `task identifier returned by Generate Audio`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "input": "string",
      "metadata": {
        "createdAt": "string",
        "endedAt": "string",
        "quotaFrozen": 1,
        "quotaUsage": 1,
        "startedAt": "string"
      },
      "status": "string",
      "task": {
        "createTime": 1,
        "deleted": true,
        "favored": true,
        "id": 1,
        "status": 1,
        "type": "string",
        "updateTime": 1,
        "userId": 1
      },
      "taskId": "string",
      "works": [
        {
          "contentType": "string",
          "cover": {
            "resource": "string"
          },
          "deleted": true,
          "publishStatus": "string",
          "resource": {
            "duration": 1,
            "resource": "string",
            "resourceWithoutWatermark": "string"
          },
          "status": 1,
          "workId": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `input` | string |  |
| `metadata.createdAt` | string |  |
| `metadata.endedAt` | string |  |
| `metadata.quotaFrozen` | number |  |
| `metadata.quotaUsage` | number |  |
| `metadata.startedAt` | string |  |
| `status` | string |  |
| `task.createTime` | number |  |
| `task.deleted` | boolean |  |
| `task.favored` | boolean |  |
| `task.id` | number |  |
| `task.status` | number |  |
| `task.type` | string |  |
| `task.updateTime` | number |  |
| `task.userId` | number |  |
| `taskId` | string |  |
| `works[].contentType` | string |  |
| `works[].cover.resource` | string |  |
| `works[].deleted` | boolean |  |
| `works[].publishStatus` | string |  |
| `works[].resource.duration` | number |  |
| `works[].resource.resource` | string |  |
| `works[].resource.resourceWithoutWatermark` | string |  |
| `works[].status` | number |  |
| `works[].workId` | number |  |

## Native endpoint

Through the native PiAPI/MMAudio API, this operation is `GET /api/v1/task/{task_id}` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

