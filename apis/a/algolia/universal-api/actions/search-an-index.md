# Algolia: Search an Index

Searches one Algolia index for matching records.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-an-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-an-index/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-an-index/run', {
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
| `indexName` | string | yes | The name of the Algolia index to search. |
| `params` | string | no | URL-encoded Algolia search parameters. Example: `query=Wizard&hitsPerPage=5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hits": [
        {}
      ],
      "hitsPerPage": 1,
      "nbHits": 1,
      "nbPages": 1,
      "page": 1,
      "params": "string",
      "processingTimeMS": 1,
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hits` | array<object> |  |
| `hitsPerPage` | number |  |
| `nbHits` | number |  |
| `nbPages` | number |  |
| `page` | number |  |
| `params` | string |  |
| `processingTimeMS` | number |  |
| `query` | string |  |

## Native endpoint

Through the native Algolia API, this operation is `POST /1/indexes/:indexName/query` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-an-index.md) for the provider-specific parameters and requirements.

