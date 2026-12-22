# TranslatePlus: Translate Subtitles

Translates subtitle files in TranslatePlus while preserving timing.

```
POST https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/translate-subtitles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TranslatePlus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/translate-subtitles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "format": "string",
    "content": "string",
    "source": "string",
    "target": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/translate-subtitles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "format": "string",
      "content": "string",
      "source": "string",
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
| `format` | string | yes |  |
| `content` | string | yes |  |
| `source` | string | yes |  |
| `target` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "format": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `format` | string |  |

## Native endpoint

Through the native TranslatePlus API, this operation is `POST /v2/translate/subtitles` (base URL `https://api.translateplus.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/translate-subtitles.md) for the provider-specific parameters and requirements.

