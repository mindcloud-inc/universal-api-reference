# CloudConvert: Create Convert Task

Creates a convert task in CloudConvert.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-convert-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudConvert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-convert-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input[]": [
      "string"
    ],
    "outputFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-convert-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input[]": ["string"],
      "outputFormat": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input[]` | array<string> | yes | One or more input task IDs to convert. |
| `outputFormat` | string | yes | Target file format. |
| `inputFormat` | string | no | Optional input file format. |
| `filename` | string | no | Optional output filename. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engine` | string | no | Optional conversion engine. |
| `engineVersion` | string | no | Optional conversion engine version. |
| `timeout` | number | no | Optional timeout in seconds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "copyOfTaskId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "credits": "string",
      "dependsOnTaskIds": [
        "string"
      ],
      "endedAt": "string",
      "engine": "string",
      "engineVersion": "string",
      "hostName": "Ava Chen",
      "id": "string",
      "jobId": "string",
      "links": {
        "self": "https://example.com"
      },
      "message": "string",
      "operation": "string",
      "percent": 1,
      "priority": 1,
      "region": "string",
      "result": "string",
      "retryOfTaskId": "string",
      "startedAt": "string",
      "status": "string",
      "storage": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `copyOfTaskId` | string |  |
| `createdAt` | date |  |
| `credits` | string |  |
| `dependsOnTaskIds` | array<string> |  |
| `endedAt` | string |  |
| `engine` | string |  |
| `engineVersion` | string |  |
| `hostName` | string |  |
| `id` | string |  |
| `jobId` | string |  |
| `links.self` | string |  |
| `message` | string |  |
| `operation` | string |  |
| `percent` | number |  |
| `priority` | number |  |
| `region` | string |  |
| `result` | string |  |
| `retryOfTaskId` | string |  |
| `startedAt` | string |  |
| `status` | string |  |
| `storage` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native CloudConvert API, this operation is `POST /convert` (base URL `https://api.cloudconvert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-convert-task.md) for the provider-specific parameters and requirements.

