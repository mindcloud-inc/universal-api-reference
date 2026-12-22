# Yoast SEO: Get Term SEO Metadata

Retrieves Yoast SEO metadata for a taxonomy term.

```
POST https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-term-seo-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yoast SEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-term-seo-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxonomyRoute": "string",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-term-seo-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxonomyRoute": "string",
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
| `taxonomyRoute` | string | yes | WordPress REST route for the taxonomy terms collection, such as categories or post_tag. |
| `id` | number | yes | Numeric ID of the taxonomy term to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "count": 1,
      "description": "string",
      "id": 1,
      "link": "https://example.com",
      "meta": [
        "string"
      ],
      "name": "Ava Chen",
      "parent": 1,
      "slug": "string",
      "taxonomy": "string",
      "yoastHead": "string",
      "yoastHeadJson": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object |  |
| `count` | number |  |
| `description` | string |  |
| `id` | number |  |
| `link` | string |  |
| `meta` | array<string> |  |
| `name` | string |  |
| `parent` | number |  |
| `slug` | string |  |
| `taxonomy` | string |  |
| `yoastHead` | string |  |
| `yoastHeadJson` | object |  |

## Native endpoint

Through the native Yoast SEO API, this operation is `GET /wp/v2/:taxonomyRoute/:id` (base URL `{{credentials.siteUrl}}/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-term-seo-metadata.md) for the provider-specific parameters and requirements.

