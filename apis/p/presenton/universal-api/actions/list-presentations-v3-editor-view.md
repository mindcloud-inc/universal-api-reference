# Presenton: List Presentations V3 Editor View



```
POST https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations-v3-editor-view/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Presenton `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations-v3-editor-view/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations-v3-editor-view/run', {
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
      "page": 1,
      "pageSize": 1,
      "results": [
        [
          {}
        ]
      ],
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number |  |
| `pageSize` | number |  |
| `results[]` | array<object> |  |
| `results[].createdAt` | string |  |
| `results[].id` | string |  |
| `results[].nSlides` | number |  |
| `results[].slides[]` | array<object> |  |
| `results[].slides[].id` | string |  |
| `results[].slides[].layout` | string |  |
| `results[].title` | string |  |
| `results[].type` | string |  |
| `results[].updatedAt` | string |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Presenton API, this operation is `GET /api/v3/presentation/all/ui` (base URL `https://api.presenton.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-presentations-v3-editor-view.md) for the provider-specific parameters and requirements.

