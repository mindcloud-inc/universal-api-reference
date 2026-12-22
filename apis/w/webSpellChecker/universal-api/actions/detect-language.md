# WebSpellChecker: Detect Language

Finds likely languages for text in WebSpellChecker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/detect-language/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebSpellChecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/detect-language/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Paste the text whose language you want to detect."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/detect-language/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Paste the text whose language you want to detect."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to analyze for language detection. Example: `Paste the text whose language you want to detect.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "LangName": "Ava Chen",
          "LangShortCode": "string",
          "Proportion": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Detected language candidates. |
| `items[].LangName` | string | Detected language display name. |
| `items[].LangShortCode` | string | Detected language code. |
| `items[].Proportion` | number | Confidence proportion for the detected language. |

## Native endpoint

Through the native WebSpellChecker API, this operation is `GET /` (base URL `https://svc.webspellchecker.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-language.md) for the provider-specific parameters and requirements.

