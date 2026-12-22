# Google Slides: Replace All Text

Replaces every occurrence of a text or pattern across the presentation, useful for filling template placeholders.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/replace-all-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Slides `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/replace-all-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "presentationId": "string",
    "containsText.text": "{{customer_name}}",
    "replaceText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/replace-all-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "presentationId": "string",
      "containsText.text": "{{customer_name}}",
      "replaceText": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presentationId` | list<string> | yes | The ID of the presentation to update. |
| `containsText` | object | no |  |
| `containsText.text` | string | yes | The text to search for in shapes and tables. Example: `{{customer_name}}`. |
| `containsText.matchCase` | boolean | no | Whether the search is case sensitive. |
| `replaceText` | string | yes | Text that replaces each match. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `containsText.searchByRegex` | boolean | no | Treat the search text as a regular expression; backslashes must be escaped. |
| `pageObjectIds[]` | array<string> | no | Limit the change to these slide IDs. Applies to all slides when empty. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "replies": [
        {
          "replaceAllText": {
            "occurrencesChanged": 1
          }
        }
      ],
      "presentationId": "string",
      "writeControl": {
        "requiredRevisionId": "string"
      },
      "commentUpdateState": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `replies[].replaceAllText.occurrencesChanged` | number | Number of occurrences that were replaced. |
| `presentationId` | string | The ID of the presentation that was updated. |
| `writeControl.requiredRevisionId` | string | Revision ID of the presentation after the update, usable for conditional writes. |
| `commentUpdateState` | string | Whether the request changed comments. |

## Native endpoint

Through the native Google Slides API, this operation is `POST /v1/presentations/[:presentationId]\:batchUpdate` (base URL `https://slides.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-all-text.md) for the provider-specific parameters and requirements.

