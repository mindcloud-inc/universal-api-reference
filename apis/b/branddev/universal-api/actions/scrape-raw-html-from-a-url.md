# Brand.dev: Scrape Raw HTML from a URL

Retrieves raw HTML from a URL using Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-raw-html-from-a-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-raw-html-from-a-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-raw-html-from-a-url/run', {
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
| `url` | string | yes | Full URL to scrape raw HTML from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "html": "string",
      "success": true,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `html` | string |  |
| `success` | boolean |  |
| `url` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /web/scrape/html` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-raw-html-from-a-url.md) for the provider-specific parameters and requirements.

