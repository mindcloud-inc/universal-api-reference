# zipBoard: Get Files

Retrieves files from zipBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a zipBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `owner` | boolean | no | Return files created by the authenticated user. |
| `projectId` | string | no | Optional project ID to return files for. |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "fileDescription": "string",
      "filePath": "string",
      "Id": "string",
      "orgId": "string",
      "projectId": "string",
      "taskCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string |  |
| `fileDescription` | string |  |
| `filePath` | string |  |
| `Id` | string |  |
| `orgId` | string |  |
| `projectId` | string |  |
| `taskCount` | number |  |

## Native endpoint

Through the native zipBoard API, this operation is `GET /files` (base URL `https://app.zipboard.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-files.md) for the provider-specific parameters and requirements.

