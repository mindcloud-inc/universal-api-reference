# Queue: Get Project Columns

Retrieves columns for a Queue project.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-columns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-project-columns/run', {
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
| `projectId` | string | yes | Required path parameter from projects/:project_id/columns. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "finished": true,
      "id": "string",
      "position": 1,
      "stage": "string",
      "startTimer": true,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `finished` | boolean |  |
| `id` | string |  |
| `position` | number |  |
| `stage` | string |  |
| `startTimer` | boolean |  |
| `title` | string |  |

## Native endpoint

Through the native Queue API, this operation is `GET projects/:project_id/columns` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-columns.md) for the provider-specific parameters and requirements.

