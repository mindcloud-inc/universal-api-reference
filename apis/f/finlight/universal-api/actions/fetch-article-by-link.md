# finlight: Fetch Article By Link

Retrieves a single finlight article by URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/finlight/actions/fetch-article-by-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a finlight `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finlight/actions/fetch-article-by-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finlight/actions/fetch-article-by-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link` | string | yes | Article URL to look up. |
| `includeContent` | boolean | no | Include the full article content in the response. |
| `includeEntities` | boolean | no | Include company entities when the subscription tier supports them. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        "string"
      ],
      "countries": [
        "string"
      ],
      "images": [
        "string"
      ],
      "language": "string",
      "link": "https://example.com",
      "publishDate": "2026-05-07T12:00:00.000Z",
      "source": "string",
      "summary": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<string> | Article category labels. |
| `countries` | array<string> | Country codes associated with the article. |
| `images` | array<string> | Image URLs returned for the article. |
| `language` | string | Language code for the article. |
| `link` | string | Canonical article URL. |
| `publishDate` | date | Article publication timestamp. |
| `source` | string | Source domain for the article. |
| `summary` | string | Article summary text. |
| `title` | string | Article title. |

## Native endpoint

Through the native finlight API, this operation is `GET /v2/articles/by-link` (base URL `https://api.finlight.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-article-by-link.md) for the provider-specific parameters and requirements.

