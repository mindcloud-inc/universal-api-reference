# Lara Translate: Translate text

Translates text from one language to another in Lara Translate.

```
POST https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/translate-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lara Translate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/translate-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text[]": [
      {}
    ],
    "target": "it-IT"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/translate-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text[]": [{}],
      "target": "it-IT"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text[]` | array<object> | yes | Array of text blocks to translate. Each item should include text and a translatable boolean. |
| `source` | string | no | Optional source language code such as en-US. Example: `en-US`. |
| `target` | string | yes | Target language code such as it-IT. Example: `it-IT`. |
| `context` | string | no | Optional context to improve translation quality. |
| `instructions[]` | array<string> | no | Optional list of short localization directives. |
| `source_hint` | string | no | Optional language hint to guide detection. Example: `en-US`. |
| `adapt_to[]` | array<string> | no | Optional list of translation memory IDs to adapt to. |
| `style` | list | no | Optional translation style. One of: `Creative`, `Faithful`, `Fluid`. |
| `reasoning` | boolean | no | Whether to include reasoning in the translation response. |
| `content_type` | list | no | Content type of the source text. One of: `HTML`, `Plain text`, `XLIFF`. |
| `no_trace` | boolean | no | If true, Lara does not store the translation in logs. |
| `priority` | list | no | Optional translation request priority. One of: `Background`, `Normal`. |
| `timeout_in_millis` | number | no | Custom timeout for the translation request in milliseconds. Maximum 300000. Example: `2000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "text": "string",
      "translatable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `text` | string | Translated text block. |
| `translatable` | boolean | Whether the block is translatable. |

## Native endpoint

Through the native Lara Translate API, this operation is `POST /` (base URL `https://mcp-v2.laratranslate.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/translate-text.md) for the provider-specific parameters and requirements.

