# Retell AI: List Retell LLMs

Retrieves Retell LLMs from Retell AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-retell-llms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Retell AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-retell-llms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-retell-llms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paginationKeyVersion` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "generalPrompt": "string",
      "generalTools": [
        [
          {}
        ]
      ],
      "isPublished": true,
      "lastModificationTimestamp": 1,
      "llmId": "string",
      "model": "string",
      "startSpeaker": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `generalPrompt` | string |  |
| `generalTools[]` | array<object> |  |
| `generalTools[].description` | string |  |
| `generalTools[].name` | string |  |
| `generalTools[].transferDestination` | object |  |
| `generalTools[].transferDestination.number` | string |  |
| `generalTools[].transferDestination.type` | string |  |
| `generalTools[].transferOption` | object |  |
| `generalTools[].transferOption.coldTransferMode` | string |  |
| `generalTools[].transferOption.type` | string |  |
| `generalTools[].type` | string |  |
| `isPublished` | boolean |  |
| `lastModificationTimestamp` | number |  |
| `llmId` | string |  |
| `model` | string |  |
| `startSpeaker` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Retell AI API, this operation is `GET /list-retell-llms` (base URL `https://api.retellai.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-retell-llms.md) for the provider-specific parameters and requirements.

