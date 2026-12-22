# Algolia: Search for Rules

Searches for rules in an Algolia index.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | Name of the index on which to search rules. |
| `query` | string | no | Text query to match rule object IDs or descriptions. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `anchoring` | string | no | Anchoring strategy for rule conditions. |
| `context` | string | no | Rule context to filter by. |
| `page` | number | no | Results page number. |
| `hitsPerPage` | number | no | Maximum number of rules to return. |
| `enabled` | boolean | no | Whether to return only enabled or disabled rules. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hits": [
        {}
      ],
      "nbHits": 1,
      "nbPages": 1,
      "page": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hits` | array<object> |  |
| `nbHits` | number |  |
| `nbPages` | number |  |
| `page` | number |  |

## Native endpoint

Through the native Algolia API, this operation is `POST /1/indexes/:indexName/rules/search` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-for-rules.md) for the provider-specific parameters and requirements.

