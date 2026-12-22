# SE Ranking Data: Get backlink anchor texts

Retrieves backlink anchor texts from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-anchor-texts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-anchor-texts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-anchor-texts/run', {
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
      "anchors": [
        {
          "anchor": "string",
          "backlinks": 1,
          "dofollowBacklinks": 1,
          "firstSeen": "string",
          "lastVisited": "string",
          "nofollowBacklinks": 1,
          "refdomains": 1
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
| `anchors` | array<object> | Anchor text rows. |
| `anchors[].anchor` | string |  |
| `anchors[].backlinks` | number |  |
| `anchors[].dofollowBacklinks` | number |  |
| `anchors[].firstSeen` | string |  |
| `anchors[].lastVisited` | string |  |
| `anchors[].nofollowBacklinks` | number |  |
| `anchors[].refdomains` | number |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/anchors` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-backlink-anchor-texts.md) for the provider-specific parameters and requirements.

