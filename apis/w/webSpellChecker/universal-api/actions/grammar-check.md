# WebSpellChecker: Grammar Check

Checks text for grammar issues in WebSpellChecker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/grammar-check/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebSpellChecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/grammar-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Paste the text to grammar-check."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/grammar-check/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Paste the text to grammar-check."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slang` | string | no | Language code to use for grammar checks. Default: `en_US`. Example: `en_US`. |
| `text` | string | yes | The text to grammar-check. Example: `Paste the text to grammar-check.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "matches": [
            {
              "length": 1,
              "message": "string",
              "offset": 1,
              "rule": {
                "category": "string",
                "id": "string"
              },
              "suggestions": [
                "string"
              ]
            }
          ],
          "sentence": "string"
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
| `items` | array<object> | Sentences returned by the grammar check. |
| `items[].matches` | array<object> | Detected grammar matches for the sentence. |
| `items[].matches[].length` | number | Length of the matched text span. |
| `items[].matches[].message` | string | Provider message for the grammar finding. |
| `items[].matches[].offset` | number | Character offset of the finding. |
| `items[].matches[].rule` | object | Rule metadata. |
| `items[].matches[].rule.category` | string | Rule category. |
| `items[].matches[].rule.id` | string | Rule identifier. |
| `items[].matches[].suggestions` | array<string> | Suggested corrections. |
| `items[].sentence` | string | Sentence text that was analyzed. |

## Native endpoint

Through the native WebSpellChecker API, this operation is `GET /` (base URL `https://svc.webspellchecker.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/grammar-check.md) for the provider-specific parameters and requirements.

