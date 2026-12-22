# Wodely: List Task POD/POC Files



```
POST https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-task-podpoc-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wodely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-task-podpoc-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskGuid": "your-task-guid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-task-podpoc-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskGuid": "your-task-guid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskGuid` | string | yes | Task identifier returned by Wodely. Example: `your-task-guid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "createdDateTime": "string",
      "createdUserId": "string",
      "data": "string",
      "fileDesc": "string",
      "fileGuid": "string",
      "fileName": "Ava Chen",
      "id": 1,
      "taskId": 1,
      "typeId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | File MIME content type. |
| `createdDateTime` | string | File creation timestamp in UTC. |
| `createdUserId` | string | User identifier that created the file. |
| `data` | string | Encoded file data returned by Wodely. |
| `fileDesc` | string | File description. |
| `fileGuid` | string | File GUID. |
| `fileName` | string | File name. |
| `id` | number | File identifier. |
| `taskId` | number | Numeric task identifier linked to the file. |
| `typeId` | number | Wodely file type identifier. |

## Native endpoint

Through the native Wodely API, this operation is `GET /v2/taskFiles/[:taskGuid]` (base URL `https://api.wodely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-podpoc-files.md) for the provider-specific parameters and requirements.

