# WebSpellChecker: Check Spelling

Checks text for spelling errors in WebSpellChecker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/check-spelling/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebSpellChecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/check-spelling/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Paste the text to spell-check."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/check-spelling/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Paste the text to spell-check."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to spell-check. Example: `Paste the text to spell-check.`. |
| `slang` | string | no | Language code to use for spelling. Default: `en_US`. Example: `en_US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "suggestions": [
            "string"
          ],
          "ud": true,
          "url": true,
          "word": "string"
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
| `items` | array<object> | Misspelled words returned by the spelling check. |
| `items[].suggestions` | array<string> | Suggested spellings. |
| `items[].ud` | boolean | Whether the word comes from a user dictionary. |
| `items[].url` | boolean | Whether the token is recognized as a URL. |
| `items[].word` | string | Original misspelled word. |

## Native endpoint

Through the native WebSpellChecker API, this operation is `GET /` (base URL `https://svc.webspellchecker.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-spelling.md) for the provider-specific parameters and requirements.

