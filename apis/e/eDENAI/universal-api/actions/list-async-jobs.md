# EDEN AI: List Async Jobs

Retrieves asynchronous jobs from EDEN AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/list-async-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EDEN AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/list-async-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/list-async-jobs/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "limit": 1,
      "page": 1,
      "total": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Async jobs returned by Eden AI. |
| `limit` | number | Page size used for the response. |
| `page` | number | Current page number. |
| `total` | number | Total number of async jobs. |
| `totalPages` | number | Total number of pages. |

## Native endpoint

Through the native EDEN AI API, this operation is `GET /universal-ai/async` (base URL `https://api.edenai.run/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-async-jobs.md) for the provider-specific parameters and requirements.

