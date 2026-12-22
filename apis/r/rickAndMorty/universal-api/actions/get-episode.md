# Rick and Morty: Get Episode



```
POST https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/get-episode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rick and Morty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/get-episode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/get-episode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Episode identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "air_date": "string",
      "characters": [
        "string"
      ],
      "created": "string",
      "episode": "string",
      "id": 1,
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `air_date` | string | air_date |
| `characters` | array | characters |
| `created` | string | created |
| `episode` | string | episode |
| `id` | number | id |
| `name` | string | name |
| `url` | string | url |

## Native endpoint

Through the native Rick and Morty API, this operation is `GET /episode/:id` (base URL `https://rickandmortyapi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-episode.md) for the provider-specific parameters and requirements.

