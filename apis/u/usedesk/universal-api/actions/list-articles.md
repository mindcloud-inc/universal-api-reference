# Usedesk: List Articles

Retrieves a list of knowledge base articles from Usedesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Usedesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-articles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Knowledge base ID in the system. |
| `articleIds` | string | no | Article IDs, separated by commas. |
| `categoryIds` | string | no | Category IDs, separated by commas. |
| `collectionIds` | string | no | Section IDs, separated by commas. |
| `order` | string | no | Sort order: asc or desc. |
| `query` | string | no | Search string for article title and text. |
| `sort` | string | no | Sort field. |
| `type` | string | no | Filter by article visibility: public or private. |
| `count` | number | no | Number of articles per page. |
| `page` | number | no | Page number. |
| `shortText` | number | no | Return trimmed search results when query is provided. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category_id": 1,
      "collection_id": 1,
      "created_at": "string",
      "id": 1,
      "is_rating": 1,
      "order": 1,
      "public": 1,
      "rating": {},
      "text": "string",
      "title": "string",
      "views": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category_id` | number |  |
| `collection_id` | number |  |
| `created_at` | string |  |
| `id` | number |  |
| `is_rating` | number |  |
| `order` | number |  |
| `public` | number |  |
| `rating` | object |  |
| `text` | string |  |
| `title` | string |  |
| `views` | number |  |

## Native endpoint

Through the native Usedesk API, this operation is `GET /support/:account_id/articles/list` (base URL `https://secure.usedesk.com/uapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-articles.md) for the provider-specific parameters and requirements.

