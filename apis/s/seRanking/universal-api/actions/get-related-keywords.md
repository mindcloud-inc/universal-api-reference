# SE Ranking Data: Get related keywords

Retrieves related keywords from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-related-keywords/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-related-keywords/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "seo tools",
    "source": "us"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-related-keywords/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "seo tools",
      "source": "us"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | yes | Keyword phrase (for example: seo tools). Example: `seo tools`. |
| `source` | string | yes | Regional database code (for example: us). Example: `us`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "keywords": [
        {
          "competition": 1,
          "cpc": 1,
          "difficulty": 1,
          "intents": [
            "string"
          ],
          "keyword": "string",
          "relevance": 1,
          "serpFeatures": [
            "string"
          ],
          "volume": 1
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `keywords` | array<object> | Related keyword rows with metrics. |
| `keywords[].competition` | number |  |
| `keywords[].cpc` | number |  |
| `keywords[].difficulty` | number |  |
| `keywords[].intents` | array<string> |  |
| `keywords[].keyword` | string |  |
| `keywords[].relevance` | number |  |
| `keywords[].serpFeatures` | array<string> |  |
| `keywords[].volume` | number |  |
| `total` | number | Total related keywords available. |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /keywords/related` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-related-keywords.md) for the provider-specific parameters and requirements.

