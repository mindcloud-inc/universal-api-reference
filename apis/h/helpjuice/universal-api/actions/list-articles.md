# Helpjuice: List Articles

Retrieves articles from Helpjuice.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Helpjuice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-articles/run', {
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
| `accessibility` | number | no | Filter articles by accessibility. 1 public, 0 internal, 2 private. |
| `isPublished` | boolean | no | Filter articles by published state. |
| `createdSince` | string | no | Only return articles created on or after this date in dd-mm-yyyy format. |
| `updatedSince` | string | no | Only return articles updated on or after this date in dd-mm-yyyy format. |
| `language` | string | no | Filter articles by language shortcode such as en_us. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articles": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articles` | array<object> | The Helpjuice articles. |
| `meta` | object | Pagination metadata. |

## Native endpoint

Through the native Helpjuice API, this operation is `GET /articles` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-articles.md) for the provider-specific parameters and requirements.

