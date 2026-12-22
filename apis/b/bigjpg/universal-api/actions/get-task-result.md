# Bigjpg: Get Task Result

Retrieves task results from Bigjpg by task ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigjpg/actions/get-task-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bigjpg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigjpg/actions/get-task-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskIds": "tid1,tid2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigjpg/actions/get-task-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskIds": "tid1,tid2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskIds` | string | yes | One or more Bigjpg task IDs, comma-separated in the request path. Accepts multiple values in one string, delimited by `,`. Example: `tid1,tid2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Task processing status from Bigjpg. |
| `url` | string | Result image URL when Bigjpg has completed the task. |

## Native endpoint

Through the native Bigjpg API, this operation is `GET /task/:taskIds` (base URL `https://bigjpg.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-result.md) for the provider-specific parameters and requirements.

