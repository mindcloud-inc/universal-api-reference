# Lara Translate: Detect language

Detects the source language of text in Lara Translate.

```
POST https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/detect-language/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lara Translate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/detect-language/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/detect-language/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text to detect language for. |
| `hint` | string | no | Optional language hint to guide detection. Example: `en`. |
| `passlist[]` | array<string> | no | Optional list of allowed language codes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "language": "string",
      "predictions": [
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
| `contentType` | string | Detected content type. |
| `language` | string | Detected language code. |
| `predictions` | array<object> | Candidate language predictions with confidence. |

## Native endpoint

Through the native Lara Translate API, this operation is `POST /` (base URL `https://mcp-v2.laratranslate.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-language.md) for the provider-specific parameters and requirements.

