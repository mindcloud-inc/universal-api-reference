# xAI: List Batch Results

Retrieves batch results from the xAI API.

```
POST https://connect.mindcloud.co/v2/universal/apps/xAI/actions/list-batch-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xAI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xAI/actions/list-batch-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xAI/actions/list-batch-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `batch_id` | string | no | Batch identifier whose results should be listed. |
| `pagination_token` | string | no | Page token from a previous list results response. |
| `limit` | number | no | Maximum results to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination_token": "string",
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination_token` | string |  |
| `results` | array<object> |  |

## Native endpoint

Through the native xAI API, this operation is `GET /batches/:batch_id/results` (base URL `https://api.x.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batch-results.md) for the provider-specific parameters and requirements.

