# Algolia: Browse for Records

Browses records in an Algolia index.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/browse-for-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/browse-for-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/browse-for-records/run', {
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
| `indexName` | string | yes | The name of the Algolia index to browse. |
| `params` | string | no | URL-encoded Algolia browse parameters. Example: `hitsPerPage=3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "hits": [
        {}
      ],
      "hitsPerPage": 1,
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
| `cursor` | string |  |
| `hits` | array<object> |  |
| `hitsPerPage` | number |  |
| `nbHits` | number |  |
| `nbPages` | number |  |
| `page` | number |  |

## Native endpoint

Through the native Algolia API, this operation is `POST /1/indexes/:indexName/browse` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/browse-for-records.md) for the provider-specific parameters and requirements.

