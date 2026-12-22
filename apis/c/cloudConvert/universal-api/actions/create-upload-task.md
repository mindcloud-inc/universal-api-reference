# CloudConvert: Create Upload Task

Creates an upload task in CloudConvert.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-upload-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudConvert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-upload-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/create-upload-task/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `redirect` | string | no | Optional redirect URL after the upload has finished. |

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
      "endedAt": "string",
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
      "result": {
        "form": {
          "parameters": {
            "acl": "string",
            "key": "string",
            "policy": "string",
            "successActionStatus": "string",
            "xAmzAlgorithm": "string",
            "xAmzCredential": "string",
            "xAmzDate": "string",
            "xAmzSignature": "string"
          },
          "url": "https://example.com"
        }
      },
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
| `endedAt` | string |  |
| `hostName` | string |  |
| `id` | string |  |
| `jobId` | string |  |
| `links.self` | string |  |
| `message` | string |  |
| `operation` | string |  |
| `percent` | number |  |
| `priority` | number |  |
| `region` | string |  |
| `result.form.parameters.acl` | string |  |
| `result.form.parameters.key` | string |  |
| `result.form.parameters.policy` | string |  |
| `result.form.parameters.successActionStatus` | string |  |
| `result.form.parameters.xAmzAlgorithm` | string |  |
| `result.form.parameters.xAmzCredential` | string |  |
| `result.form.parameters.xAmzDate` | string |  |
| `result.form.parameters.xAmzSignature` | string |  |
| `result.form.url` | string |  |
| `retryOfTaskId` | string |  |
| `startedAt` | string |  |
| `status` | string |  |
| `storage` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native CloudConvert API, this operation is `POST /import/upload` (base URL `https://api.cloudconvert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-upload-task.md) for the provider-specific parameters and requirements.

