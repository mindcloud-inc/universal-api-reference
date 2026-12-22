# ScrapingDog: Search Google Lens

Retrieves Google Lens results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-lens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-lens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-lens/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Google Lens URL, typically a lens.google.com upload-by-url link. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lens_results": {
        "link": "https://example.com",
        "position": 1,
        "source": "string",
        "source_favicon": "string",
        "thumbnail": "string",
        "title": "string"
      },
      "related_searches": {
        "link": "https://example.com",
        "thumbnail": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lens_results` | array<object> |  |
| `lens_results.link` | string |  |
| `lens_results.position` | number |  |
| `lens_results.source` | string |  |
| `lens_results.source_favicon` | string |  |
| `lens_results.thumbnail` | string |  |
| `lens_results.title` | string |  |
| `related_searches` | array<object> |  |
| `related_searches.link` | string |  |
| `related_searches.thumbnail` | string |  |
| `related_searches.title` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_lens` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-lens.md) for the provider-specific parameters and requirements.

