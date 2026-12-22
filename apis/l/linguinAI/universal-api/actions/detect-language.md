# Linguin AI: Detect Language



```
POST https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/detect-language/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linguin AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/detect-language/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "What language is this?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/detect-language/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "What language is this?"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | The text to analyze for language detection. Example: `What language is this?`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Detected languages ordered by confidence. |

## Native endpoint

Through the native Linguin AI API, this operation is `POST /v2/detect/language` (base URL `https://api.linguin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-language.md) for the provider-specific parameters and requirements.

