# SEOTakeoff: Score Article Quality



```
POST https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/score-article-quality/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SEOTakeoff `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/score-article-quality/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/score-article-quality/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Article content to score. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `metadata` | object | no | Optional metadata object to include with scoring. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "breakdown": {},
      "grade": "string",
      "overall_score": 1,
      "passed": true,
      "recommendations": [
        "string"
      ],
      "scored_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `breakdown` | object |  |
| `grade` | string |  |
| `overall_score` | number |  |
| `passed` | boolean |  |
| `recommendations` | array<string> |  |
| `scored_at` | date |  |

## Native endpoint

Through the native SEOTakeoff API, this operation is `POST /api/v1/quality/score` (base URL `https://api.seotakeoff.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/score-article-quality.md) for the provider-specific parameters and requirements.

