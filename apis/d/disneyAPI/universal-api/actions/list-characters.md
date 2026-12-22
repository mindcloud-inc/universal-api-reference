# Disney API: List Characters



```
POST https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/list-characters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Disney API `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/list-characters/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/list-characters/run', {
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
| `name` | string | no | Character name filter documented by Disney API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "_id": 1,
          "films": [
            "string"
          ],
          "imageUrl": "https://example.com",
          "name": "Ava Chen",
          "tvShows": [
            "string"
          ],
          "url": "https://example.com"
        }
      ],
      "info": {
        "count": 1,
        "nextPage": "string",
        "previousPage": "string",
        "totalPages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[]._id` | number |  |
| `data[].films` | array<string> |  |
| `data[].imageUrl` | string |  |
| `data[].name` | string |  |
| `data[].tvShows` | array<string> |  |
| `data[].url` | string |  |
| `info` | object |  |
| `info.count` | number |  |
| `info.nextPage` | string |  |
| `info.previousPage` | string |  |
| `info.totalPages` | number |  |

## Native endpoint

Through the native Disney API API, this operation is `GET /character` (base URL `https://api.disneyapi.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-characters.md) for the provider-specific parameters and requirements.

