# Plaud AI: Get Transcript



```
POST https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-transcript/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plaud AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-transcript/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plaud/actions/get-transcript/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    },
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
| `fileId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "endTime": 1,
      "originalSpeaker": "string",
      "speaker": "string",
      "startTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `endTime` | number |  |
| `originalSpeaker` | string |  |
| `speaker` | string |  |
| `startTime` | number |  |

## Native endpoint

Through the native Plaud AI API, this operation is `POST /mcp` (base URL `https://mcp.plaud.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-transcript.md) for the provider-specific parameters and requirements.

