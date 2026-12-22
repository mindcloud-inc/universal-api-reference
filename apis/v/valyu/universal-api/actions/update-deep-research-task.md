# Valyu: Update DeepResearch Task



```
POST https://connect.mindcloud.co/v2/universal/apps/valyu/actions/update-deep-research-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Valyu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/update-deep-research-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "instruction": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/valyu/actions/update-deep-research-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "instruction": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The DeepResearch task ID. |
| `instruction` | string | yes | Follow-up instruction for the research agent. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deepresearchId": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deepresearchId` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Valyu API, this operation is `POST /deepresearch/tasks/:id/update` (base URL `https://api.valyu.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-deep-research-task.md) for the provider-specific parameters and requirements.

