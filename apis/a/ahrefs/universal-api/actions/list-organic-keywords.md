# Ahrefs: List Organic Keywords



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-keywords/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-keywords/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string",
    "date": "2026-05-07T12:00:00.000Z",
    "select": "keyword,best_position,volume,sum_traffic,keyword_difficulty"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-keywords/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "select": "keyword,best_position,volume,sum_traffic,keyword_difficulty"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Domain or URL to analyze. |
| `date` | date | yes | Report date in YYYY-MM-DD format. |
| `select` | string | yes | Comma-separated organic keyword columns to return. Default: `keyword,best_position,volume,sum_traffic,keyword_difficulty`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bestPosition": 1,
      "keyword": "string",
      "keywordDifficulty": 1,
      "sumTraffic": 1,
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bestPosition` | number | The target's best ranking position for the keyword. |
| `keyword` | string | The organic keyword phrase. |
| `keywordDifficulty` | number | Ahrefs Keyword Difficulty score (0-100) for the keyword. |
| `sumTraffic` | number | Estimated monthly organic traffic the keyword brings to the target. |
| `volume` | number | Estimated monthly search volume for the keyword. |

## Native endpoint

Through the native Ahrefs API, this operation is `GET /site-explorer/organic-keywords` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organic-keywords.md) for the provider-specific parameters and requirements.

