# HappyScribe: Retrieve Export

Retrieves an export from HappyScribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyScribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The export identifier. |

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

Through the native HappyScribe API, this operation is `GET /exports/:id` (base URL `https://www.happyscribe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-export.md) for the provider-specific parameters and requirements.

