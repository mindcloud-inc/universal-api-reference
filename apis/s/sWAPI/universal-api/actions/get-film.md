# SWAPI: Get Film



```
POST https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-film/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SWAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-film/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-film/run', {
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
| `id` | number | yes | The numeric film identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "characters": [
        "string"
      ],
      "director": "string",
      "episode_id": 1,
      "opening_crawl": "string",
      "producer": "string",
      "release_date": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `characters` | array<string> |  |
| `director` | string |  |
| `episode_id` | number |  |
| `opening_crawl` | string |  |
| `producer` | string |  |
| `release_date` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native SWAPI API, this operation is `GET /films/:id/` (base URL `https://swapi.dev/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-film.md) for the provider-specific parameters and requirements.

