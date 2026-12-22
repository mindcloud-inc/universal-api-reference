# SectorFlow.AI: Get Paged Prompt Logs



```
POST https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-paged-prompt-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SectorFlow.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-paged-prompt-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-paged-prompt-logs/run', {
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
| `pageable` | string | no | Pagination information required by the API. |
| `q` | string | no | Optional prompt log search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {}
      ],
      "empty": true,
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "pageable": {},
      "size": 1,
      "sort": {},
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array<object> |  |
| `empty` | boolean |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `pageable` | object |  |
| `size` | number |  |
| `sort` | object |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native SectorFlow.AI API, this operation is `GET /chat/prompt-logs/paged` (base URL `https://platform.sectorflow.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-paged-prompt-logs.md) for the provider-specific parameters and requirements.

