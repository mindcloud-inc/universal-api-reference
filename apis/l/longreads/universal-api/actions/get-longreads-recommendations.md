# Longreads: Get Longreads Recommendations

Retrieves Longreads article recommendations by topic.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-longreads-recommendations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-longreads-recommendations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "topics": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-longreads-recommendations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "topics": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topics` | string | yes | Comma-separated topics such as books or climate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "recommendations": [
        {}
      ],
      "tags_matched": [
        "string"
      ],
      "topics": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `recommendations` | array<object> |  |
| `tags_matched` | array<string> |  |
| `topics` | array<string> |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /longreads/v1/recommendations` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-longreads-recommendations.md) for the provider-specific parameters and requirements.

