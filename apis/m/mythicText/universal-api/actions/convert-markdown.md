# Mythic Text: Convert Markdown



```
POST https://connect.mindcloud.co/v2/universal/apps/mythicText/actions/convert-markdown/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mythic Text `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mythicText/actions/convert-markdown/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "markdown": "string",
    "target": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mythicText/actions/convert-markdown/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "markdown": "string",
      "target": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `markdown` | string | yes | Markdown content to convert. |
| `target` | string | yes | Output target. Supported values include html, web, email, gmail, googledocs, wordpress, markdown, and pdf. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "html": "string",
      "model": "string",
      "processing_time_ms": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `html` | string | Converted output returned by Mythic Text. |
| `model` | string | Model identifier reported by Mythic Text. |
| `processing_time_ms` | number | Conversion time reported by Mythic Text in milliseconds. |

## Native endpoint

Through the native Mythic Text API, this operation is `POST /convert` (base URL `https://mythictext-api.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-markdown.md) for the provider-specific parameters and requirements.

