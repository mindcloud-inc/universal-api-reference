# Mistral AI: Retrieve File

Retrieves file details from Mistral AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mistral AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The ID of the file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bytes": 1,
      "created_at": 1,
      "deleted": true,
      "expires_at": "string",
      "filename": "Ava Chen",
      "id": "string",
      "mimetype": "string",
      "num_lines": 1,
      "object": "string",
      "purpose": "string",
      "sample_type": "string",
      "signature": "string",
      "source": "string",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytes` | number |  |
| `created_at` | number |  |
| `deleted` | boolean |  |
| `expires_at` | string |  |
| `filename` | string |  |
| `id` | string |  |
| `mimetype` | string |  |
| `num_lines` | number |  |
| `object` | string |  |
| `purpose` | string |  |
| `sample_type` | string |  |
| `signature` | string |  |
| `source` | string |  |
| `visibility` | string |  |

## Native endpoint

Through the native Mistral AI API, this operation is `GET /v1/files/:file_id` (base URL `https://api.mistral.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-file.md) for the provider-specific parameters and requirements.

