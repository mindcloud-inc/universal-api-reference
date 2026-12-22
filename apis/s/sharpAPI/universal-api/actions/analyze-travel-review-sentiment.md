# SharpAPI: Analyze Travel Review Sentiment

Creates a travel review sentiment job in SharpAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/analyze-travel-review-sentiment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SharpAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/analyze-travel-review-sentiment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "We had a great stay with super comfortable rooms, but the thunderstorms kept us from enjoying the pool as much as we wanted."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/analyze-travel-review-sentiment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "We had a great stay with super comfortable rooms, but the thunderstorms kept us from enjoying the pool as much as we wanted."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Provide review text to analyze the sentiment. Example: `We had a great stay with super comfortable rooms, but the thunderstorms kept us from enjoying the pool as much as we wanted.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "statusUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | Provider job identifier for the submitted AI job. |
| `statusUrl` | string | Provider status URL for polling the AI job result. |

## Native endpoint

Through the native SharpAPI API, this operation is `POST /tth/review_sentiment` (base URL `https://sharpapi.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-travel-review-sentiment.md) for the provider-specific parameters and requirements.

