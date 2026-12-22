# Tisane Labs: Extract Text

Extracts plain text from HTML in Tisane Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/extract-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tisane Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/extract-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "<p>Clean me up</p>"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/extract-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "<p>Clean me up</p>"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Markup or text content from which readable text will be extracted. Example: `<p>Clean me up</p>`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Extracted text. |

## Native endpoint

Through the native Tisane Labs API, this operation is `POST /helper/extract_text` (base URL `https://api.tisane.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text.md) for the provider-specific parameters and requirements.

