# Brand.dev: Crawl Website Sitemap

Retrieves sitemap data from a website using Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/crawl-website-sitemap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/crawl-website-sitemap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/crawl-website-sitemap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to crawl the sitemap for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "meta": {
        "errors": 1,
        "sitemapsDiscovered": 1,
        "sitemapsFetched": 1,
        "sitemapsSkipped": 1
      },
      "success": true,
      "urls": [
        [
          "https://example.com"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `meta` | object |  |
| `meta.errors` | number |  |
| `meta.sitemapsDiscovered` | number |  |
| `meta.sitemapsFetched` | number |  |
| `meta.sitemapsSkipped` | number |  |
| `success` | boolean |  |
| `urls[]` | array<string> |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /web/scrape/sitemap` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/crawl-website-sitemap.md) for the provider-specific parameters and requirements.

