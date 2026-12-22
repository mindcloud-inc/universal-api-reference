# Browserless: Map Site Links

Retrieves discovered site links from Browserless.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserless/actions/map-site-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browserless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/map-site-links/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserless/actions/map-site-links/run', {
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
| `url` | string | yes | The base URL to crawl for links. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Optional query used to rank mapped links by relevance. |
| `limit` | number | no | Optional maximum number of links to return. |
| `sitemap` | string | no | Controls sitemap behavior. Valid values are `include`, `only`, and `skip`. |
| `includeSubdomains` | boolean | no | Whether to include URLs from subdomains. |
| `ignoreQueryParameters` | boolean | no | Whether to exclude URLs that include query parameters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": [
        "https://example.com"
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links` | array<string> | URLs returned by Browserless for the requested site map run. |
| `success` | boolean | Whether Browserless completed the site map request successfully. |

## Native endpoint

Through the native Browserless API, this operation is `POST /map` (base URL `https://production-sfo.browserless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/map-site-links.md) for the provider-specific parameters and requirements.

