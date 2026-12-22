# SE Ranking Data: List indexed pages with backlinks

Retrieves indexed pages with backlinks from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-indexed-pages-with-backlinks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-indexed-pages-with-backlinks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-indexed-pages-with-backlinks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "seranking.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Target domain or URL to analyze (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pages": [
        {
          "backlinks": 1,
          "dofollowBacklinks": 1,
          "firstSeen": "string",
          "lastVisited": "string",
          "nofollowBacklinks": 1,
          "refdomains": 1,
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pages` | array<object> | Indexed pages with backlinks. |
| `pages[].backlinks` | number |  |
| `pages[].dofollowBacklinks` | number |  |
| `pages[].firstSeen` | string |  |
| `pages[].lastVisited` | string |  |
| `pages[].nofollowBacklinks` | number |  |
| `pages[].refdomains` | number |  |
| `pages[].url` | string |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/indexed-pages` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-indexed-pages-with-backlinks.md) for the provider-specific parameters and requirements.

