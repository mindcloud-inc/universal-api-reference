# Deepgram: Get Project Model

Retrieves a project model from Deepgram.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepgram `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The Deepgram project identifier to inspect. |
| `modelId` | string | yes | The Deepgram model identifier to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "architecture": "string",
      "batch": true,
      "canonicalName": "Ava Chen",
      "formattedOutput": true,
      "languages": [
        "string"
      ],
      "name": "Ava Chen",
      "streaming": true,
      "uuid": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `architecture` | string |  |
| `batch` | boolean |  |
| `canonicalName` | string |  |
| `formattedOutput` | boolean |  |
| `languages` | array<string> |  |
| `name` | string |  |
| `streaming` | boolean |  |
| `uuid` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Deepgram API, this operation is `GET /v1/projects/:project_id/models/:model_id` (base URL `https://api.deepgram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-model.md) for the provider-specific parameters and requirements.

