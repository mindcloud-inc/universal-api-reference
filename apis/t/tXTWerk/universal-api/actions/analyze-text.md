# TXT Werk: Analyze Text

Analyzes text content in TXT Werk.

```
POST https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TXT Werk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "services": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "services": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to analyze. |
| `services` | string | yes | Comma-separated analysis services to run. |
| `language` | string | no | Optional input language; omit to let TXT Werk detect it automatically. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        {
          "confidence": 1,
          "label": "string"
        }
      ],
      "language": "string",
      "tags": [
        {
          "confidence": 1,
          "term": "string"
        }
      ],
      "text": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories[].confidence` | number |  |
| `categories[].label` | string |  |
| `language` | string |  |
| `tags[].confidence` | number |  |
| `tags[].term` | string |  |
| `text` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native TXT Werk API, this operation is `POST /rest/txt/analyzer` (base URL `https://api.txtwerk.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-text.md) for the provider-specific parameters and requirements.

