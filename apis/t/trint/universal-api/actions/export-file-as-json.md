# Trint: Export File as JSON

Exports a file as JSON from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trintId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trintId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trintId` | string | yes | The Trint file identifier to export. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paragraphs": {},
      "realtime": {},
      "speakers": {},
      "title": "string",
      "words": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paragraphs` | object | Paragraph metadata keyed by paragraph identifier. |
| `realtime` | object | Realtime metadata when the transcript originated from a realtime stream. |
| `speakers` | object | Speaker metadata keyed by speaker identifier. |
| `title` | string | Transcript title. |
| `words` | array<object> | Word-level transcript timing entries. |

## Native endpoint

Through the native Trint API, this operation is `GET /export/json/:trintId` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-file-as-json.md) for the provider-specific parameters and requirements.

