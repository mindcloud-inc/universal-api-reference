# Tisane Labs: Translate Text

Translates input text in Tisane Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/translate-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tisane Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/translate-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "en",
    "to": "es",
    "content": "Hello world"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/translate-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "en",
      "to": "es",
      "content": "Hello world"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | IETF tag for the source language, or * / a vertical-bar-delimited set for autodetect. Example: `en`. |
| `to` | string | yes | IETF tag for the target language. Example: `es`. |
| `content` | string | yes | Text content to translate or paraphrase. Example: `Hello world`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `settings` | object | no | Optional translation settings object. Example: `[object Object]`. |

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
| `response` | string | Translated or paraphrased text. |

## Native endpoint

Through the native Tisane Labs API, this operation is `POST /transform` (base URL `https://api.tisane.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/translate-text.md) for the provider-specific parameters and requirements.

