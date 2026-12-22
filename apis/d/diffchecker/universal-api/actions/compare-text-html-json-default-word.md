# Diffchecker: Compare Text (HTML JSON, Default Word)

Compares text in Diffchecker and returns a word-level HTML JSON diff.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-text-html-json-default-word/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffchecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-text-html-json-default-word/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "left": "string",
    "right": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-text-html-json-default-word/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "left": "string",
      "right": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `left` | string | yes | The left text to compare. |
| `right` | string | yes | The right text to compare. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "css": "string",
      "html": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `css` | string | CSS styles for the rendered diff. |
| `html` | string | Rendered diff HTML markup. |

## Native endpoint

Through the native Diffchecker API, this operation is `POST /text` (base URL `https://api.diffchecker.com/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-text-html-json-default-word.md) for the provider-specific parameters and requirements.

