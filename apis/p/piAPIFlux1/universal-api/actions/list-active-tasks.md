# PiAPI/Flux.1: List Active Tasks

Retrieves active task records from PiAPI/Flux.1.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIFlux1/actions/list-active-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Flux.1 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIFlux1/actions/list-active-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIFlux1/actions/list-active-tasks/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "flux": {
          "active_tasks": [
            {}
          ],
          "pending_count": 1,
          "processing_count": 1,
          "staged_count": 1
        }
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data.flux.active_tasks` | array<object> |  |
| `data.flux.pending_count` | number |  |
| `data.flux.processing_count` | number |  |
| `data.flux.staged_count` | number |  |
| `message` | string |  |

## Native endpoint

Through the native PiAPI/Flux.1 API, this operation is `GET /account/active_tasks` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-tasks.md) for the provider-specific parameters and requirements.

