# Winston AI: Compare Text



```
POST https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Winston AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstText": "Text to compare against the second input",
    "secondText": "Second text to compare"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstText": "Text to compare against the second input",
      "secondText": "Second text to compare"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstText` | string | yes | The first text to compare. Example: `Text to compare against the second input`. |
| `secondText` | string | yes | The second text to compare. Example: `Second text to compare`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits_remaining": 1,
      "credits_used": 1,
      "first_text": {},
      "second_text": {},
      "similarity_score": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_remaining` | number | Remaining Winston AI credits after the request. |
| `credits_used` | number | Credits consumed by the comparison request. |
| `first_text` | object | Similarity details for the first text. |
| `second_text` | object | Similarity details for the second text. |
| `similarity_score` | number | Overall similarity score between the two texts. |
| `status` | number | HTTP status code returned by Winston AI. |

## Native endpoint

Through the native Winston AI API, this operation is `POST /v2/text-compare` (base URL `https://api.gowinston.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-text.md) for the provider-specific parameters and requirements.

