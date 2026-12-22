# Presenton: List Presentations



```
POST https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Presenton `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presenton/actions/list-presentations/run', {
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
| `page` | number | no | Page number to return. |
| `pageSize` | number | no | Number of presentations to return per page. |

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
| `results[].title` | string |  |
| `results[].updatedAt` | string |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Presenton API, this operation is `GET /api/v1/ppt/presentation/all` (base URL `https://api.presenton.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-presentations.md) for the provider-specific parameters and requirements.

