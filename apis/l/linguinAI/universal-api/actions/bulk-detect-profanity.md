# Linguin AI: Bulk Detect Profanity



```
POST https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/bulk-detect-profanity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linguin AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/bulk-detect-profanity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q[]": "Enter one text per item"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/bulk-detect-profanity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q[]": "Enter one text per item"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q[]` | array<string> | yes | The texts to analyze for profanity. Accepts multiple values as an array. Example: `Enter one text per item`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "scores": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scores` | array<number> | Profanity scores for each submitted text, in request order. |

## Native endpoint

Through the native Linguin AI API, this operation is `POST /v2/bulk_detect/profanity` (base URL `https://api.linguin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-detect-profanity.md) for the provider-specific parameters and requirements.

