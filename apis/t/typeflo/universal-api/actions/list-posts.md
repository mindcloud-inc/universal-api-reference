# Typeflo: List Posts

Retrieves published blog posts from Typeflo.

```
POST https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeflo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | no | Filter posts by their unique slug. |
| `author` | string | no | Filter posts by author ID. |
| `title` | string | no | Filter posts by title. |
| `tocStatus` | boolean | no | Filter posts by table-of-contents status. |
| `restrictionStatus` | boolean | no | Filter posts by content restriction status. |
| `restrictionPercentage` | number | no | Filter posts by restriction percentage. |
| `isDraft` | boolean | no | Filter posts by draft status. |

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

Through the native Typeflo API, this operation is `GET /content/posts` (base URL `https://{{credentials.subdomain}}.typeflo.io/api/headless`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-posts.md) for the provider-specific parameters and requirements.

