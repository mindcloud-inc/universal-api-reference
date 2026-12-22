# ACLU: Search Nodes

Finds Torture Database nodes by keyword and filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/search-nodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ACLU `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/search-nodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keys": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/search-nodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keys": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keys` | string | yes | Search keywords exactly as documented. |
| `page` | number | no | Zero-based page number. Default: `0`. |
| `filters` | string | no | Raw Solr filter string copied from the site URL after filters=. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": 1,
      "fields": {},
      "link": "https://example.com",
      "score": 1,
      "snippet": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | number |  |
| `fields` | object |  |
| `link` | string |  |
| `score` | number |  |
| `snippet` | string |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ACLU API, this operation is `GET /searchnode/retrieve.json` (base URL `https://www.thetorturedatabase.org/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-nodes.md) for the provider-specific parameters and requirements.

