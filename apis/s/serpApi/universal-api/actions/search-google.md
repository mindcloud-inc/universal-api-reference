# SerpApi: Search Google

Retrieves Google search results from SerpApi.

```
POST https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SerpApi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    },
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
| `q` | string | yes | The Google search query to run through SerpApi. |
| `location` | string | no | Search origin location, ideally at city level. |
| `google_domain` | string | no | Google domain to use, such as google.com. |
| `gl` | string | no | Two-letter country code for Google country targeting. |
| `hl` | string | no | Two-letter Google interface language code. |
| `no_cache` | boolean | no | Set true to force a fresh SerpApi request instead of reusing cache. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayed_link": "https://example.com",
      "link": "https://example.com",
      "snippet": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayed_link` | string |  |
| `link` | string |  |
| `snippet` | string |  |
| `title` | string |  |

## Native endpoint

Through the native SerpApi API, this operation is `GET /search.json` (base URL `https://serpapi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-google.md) for the provider-specific parameters and requirements.

