# Typeflo: Get Post By Slug

Retrieves a published post from Typeflo by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/get-post-by-slug/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeflo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/get-post-by-slug/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/get-post-by-slug/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | The unique slug of the post. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "categories": [
        {}
      ],
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "docsid": "string",
      "excerpt": "string",
      "featuredImage": {},
      "id": "string",
      "isDraft": true,
      "metadescription": "string",
      "metatitle": "string",
      "opengraph": {},
      "readingTime": "string",
      "restriction": {},
      "scheduled": "string",
      "slug": "string",
      "tags": [
        {}
      ],
      "title": "string",
      "tocStatus": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `categories` | array<object> |  |
| `content` | string |  |
| `createdAt` | date |  |
| `docsid` | string |  |
| `excerpt` | string |  |
| `featuredImage` | object |  |
| `id` | string |  |
| `isDraft` | boolean |  |
| `metadescription` | string |  |
| `metatitle` | string |  |
| `opengraph` | object |  |
| `readingTime` | string |  |
| `restriction` | object |  |
| `scheduled` | string |  |
| `slug` | string |  |
| `tags` | array<object> |  |
| `title` | string |  |
| `tocStatus` | boolean |  |

## Native endpoint

Through the native Typeflo API, this operation is `GET /content/posts/:slug` (base URL `https://{{credentials.subdomain}}.typeflo.io/api/headless`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-by-slug.md) for the provider-specific parameters and requirements.

