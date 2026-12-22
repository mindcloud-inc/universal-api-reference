# SE Ranking Data: List new and lost backlinks

Retrieves new and lost backlinks from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-backlinks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-backlinks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/list-new-and-lost-backlinks/run', {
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
      "newLostBacklinks": [
        {
          "anchor": "https://example.com",
          "domainInlinkRank": 1,
          "firstSeen": "https://example.com",
          "image": true,
          "inlinkRank": 1,
          "linkType": "https://example.com",
          "newLostDate": "https://example.com",
          "newLostType": "https://example.com",
          "nofollow": true,
          "reasonLost": "https://example.com",
          "redirectChain": true,
          "redirectChainUrls": [
            "https://example.com"
          ],
          "title": "https://example.com",
          "urlFrom": "https://example.com",
          "urlTo": "https://example.com"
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
| `newLostBacklinks` | array<object> | New/lost backlink event rows. |
| `newLostBacklinks[].anchor` | string |  |
| `newLostBacklinks[].domainInlinkRank` | number |  |
| `newLostBacklinks[].firstSeen` | string |  |
| `newLostBacklinks[].image` | boolean |  |
| `newLostBacklinks[].inlinkRank` | number |  |
| `newLostBacklinks[].linkType` | string |  |
| `newLostBacklinks[].newLostDate` | string |  |
| `newLostBacklinks[].newLostType` | string |  |
| `newLostBacklinks[].nofollow` | boolean |  |
| `newLostBacklinks[].reasonLost` | string |  |
| `newLostBacklinks[].redirectChain` | boolean |  |
| `newLostBacklinks[].redirectChainUrls` | array<string> |  |
| `newLostBacklinks[].title` | string |  |
| `newLostBacklinks[].urlFrom` | string |  |
| `newLostBacklinks[].urlTo` | string |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/history` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-new-and-lost-backlinks.md) for the provider-specific parameters and requirements.

