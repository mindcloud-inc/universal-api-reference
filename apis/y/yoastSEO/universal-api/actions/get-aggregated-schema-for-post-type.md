# Yoast SEO: Get Aggregated Schema For Post Type

Retrieves aggregated schema for a post type.

```
POST https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-aggregated-schema-for-post-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yoast SEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-aggregated-schema-for-post-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yoastSEO/actions/get-aggregated-schema-for-post-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postType` | string | yes | Post type slug to aggregate, such as post, page, or product. |
| `page` | number | no | Schema aggregation page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rawBody": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rawBody` | string | Raw newline-delimited JSON-LD returned by the schema aggregator endpoint. |

## Native endpoint

Through the native Yoast SEO API, this operation is `GET /yoast/v1/schema-aggregator/get-schema/:postType/:page` (base URL `{{credentials.siteUrl}}/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-aggregated-schema-for-post-type.md) for the provider-specific parameters and requirements.

