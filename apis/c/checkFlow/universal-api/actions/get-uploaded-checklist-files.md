# CheckFlow: Get Uploaded Checklist Files



```
POST https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-uploaded-checklist-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CheckFlow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-uploaded-checklist-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskContentKey": "4cb6f84c-950f-4424-aa7b-d12608419d9b"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-uploaded-checklist-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskContentKey": "4cb6f84c-950f-4424-aa7b-d12608419d9b"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskContentKey` | string | yes | The key of the file upload task content control. Example: `4cb6f84c-950f-4424-aa7b-d12608419d9b`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CheckFlow API returns.

## Native endpoint

Through the native CheckFlow API, this operation is `GET /api/checklist/uploaded-files` (base URL `https://app.checkflow.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-uploaded-checklist-files.md) for the provider-specific parameters and requirements.

