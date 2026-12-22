# Raindrop: Parse URL



```
POST https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/parse-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raindrop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/parse-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/parse-url/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | URL to parse for metadata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "errorMessage": "string",
      "item": {
        "cover": "string",
        "excerpt": "string",
        "media": [
          {
            "link": "https://example.com",
            "type": "string"
          }
        ],
        "meta": {
          "canonical": "string",
          "possibleArticle": true,
          "site": "string",
          "tags": [
            "string"
          ]
        },
        "parser": "string",
        "title": "string",
        "type": "string"
      },
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `errorMessage` | string |  |
| `item` | object |  |
| `item.cover` | string |  |
| `item.excerpt` | string |  |
| `item.media` | array<object> |  |
| `item.media[].link` | string |  |
| `item.media[].type` | string |  |
| `item.meta` | object |  |
| `item.meta.canonical` | string |  |
| `item.meta.possibleArticle` | boolean |  |
| `item.meta.site` | string |  |
| `item.meta.tags` | array<string> |  |
| `item.parser` | string |  |
| `item.title` | string |  |
| `item.type` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Raindrop API, this operation is `GET /import/url/parse` (base URL `https://api.raindrop.io/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-url.md) for the provider-specific parameters and requirements.

