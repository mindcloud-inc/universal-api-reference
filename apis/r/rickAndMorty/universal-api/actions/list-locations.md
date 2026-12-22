# Rick and Morty: List Locations



```
POST https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rick and Morty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/list-locations/run', {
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
| `page` | number | no | Page of results. |
| `name` | string | no | Filter by name. |
| `type` | string | no | Filter by type. |
| `dimension` | string | no | Filter by dimension. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "info": {},
      "results": [
        {
          "created": "string",
          "dimension": "string",
          "id": 1,
          "name": "Ava Chen",
          "residents": [
            "string"
          ],
          "type": "string",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `info` | object | Pagination metadata. |
| `results` | array<object> | Resource results. |
| `results[].created` | string | created |
| `results[].dimension` | string | dimension |
| `results[].id` | number | id |
| `results[].name` | string | name |
| `results[].residents` | array | residents |
| `results[].type` | string | type |
| `results[].url` | string | url |

## Native endpoint

Through the native Rick and Morty API, this operation is `GET /location` (base URL `https://rickandmortyapi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

