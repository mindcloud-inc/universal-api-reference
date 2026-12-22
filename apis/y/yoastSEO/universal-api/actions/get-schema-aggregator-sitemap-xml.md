# Yoast SEO: Get Schema Aggregator Sitemap XML

Retrieves the Schema Aggregator sitemap XML.

```
POST https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-schema-aggregator-sitemap-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yoast SEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-schema-aggregator-sitemap-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-schema-aggregator-sitemap-xml/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "urlset": {},
      "xml": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `urlset` | object |  |
| `xml` | string |  |

## Native endpoint

Through the native Yoast SEO API, this operation is `GET /yoast/v1/schema-aggregator/get-xml` (base URL `{{credentials.siteUrl}}/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schema-aggregator-sitemap-xml.md) for the provider-specific parameters and requirements.

