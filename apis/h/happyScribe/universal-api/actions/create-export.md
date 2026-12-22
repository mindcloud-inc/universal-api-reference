# HappyScribe: Create Export

Creates a new export in HappyScribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/create-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyScribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/create-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "format": "txt",
    "transcriptionIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/create-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "format": "txt",
      "transcriptionIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | string | yes | Export format such as txt, docx, pdf, srt, vtt, json, or fcp. Example: `txt`. |
| `transcriptionIds[]` | array<string> | yes | One or more transcription IDs to export. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "download_link": "https://example.com",
      "format": "string",
      "id": "string",
      "state": "string",
      "transcription_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `download_link` | string |  |
| `format` | string |  |
| `id` | string |  |
| `state` | string |  |
| `transcription_ids` | array<string> |  |

## Native endpoint

Through the native HappyScribe API, this operation is `POST /exports` (base URL `https://www.happyscribe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-export.md) for the provider-specific parameters and requirements.

