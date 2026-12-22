# SE Ranking Data: Get Domain Keyword Rankings

Retrieves domain keyword rankings from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-keyword-rankings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-keyword-rankings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "source": "us",
    "domain": "seranking.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-domain-keyword-rankings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "source": "us",
      "domain": "seranking.com"
    },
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
| `source` | string | yes | Database region code (for example: us). Example: `us`. |
| `domain` | string | yes | Domain to retrieve ranking keywords for (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cpc": 1,
      "difficulty": 1,
      "intents": [
        "string"
      ],
      "keyword": "string",
      "position": 1,
      "prevPos": 1,
      "price": 1,
      "serpFeatures": [
        "string"
      ],
      "traffic": 1,
      "url": "https://example.com",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cpc` | number | Cost-per-click estimate. |
| `difficulty` | number | Keyword difficulty score. |
| `intents` | array<string> | Search intent codes. |
| `keyword` | string | Keyword phrase. |
| `position` | number | Current ranking position. |
| `prevPos` | number | Previous ranking position. |
| `price` | number | Estimated traffic value. |
| `serpFeatures` | array<string> | SERP feature flags. |
| `traffic` | number | Estimated traffic. |
| `url` | string | Ranking URL. |
| `volume` | number | Search volume. |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /domain/keywords` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-domain-keyword-rankings.md) for the provider-specific parameters and requirements.

