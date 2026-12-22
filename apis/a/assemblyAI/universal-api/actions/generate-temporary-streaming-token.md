# AssemblyAI: Generate Temporary Streaming Token

Retrieves a temporary streaming token from AssemblyAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/generate-temporary-streaming-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssemblyAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/generate-temporary-streaming-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "expiresInSeconds": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/generate-temporary-streaming-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "expiresInSeconds": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expiresInSeconds` | number | yes | Desired token expiration in seconds. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `maxSessionDurationSeconds` | number | no | Maximum session duration in seconds for the generated token. Default: `10800`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expiresInSeconds": 1,
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiresInSeconds` | number |  |
| `token` | string |  |

## Native endpoint

Through the native AssemblyAI API, this operation is `GET https://streaming.assemblyai.com/v3/token` (base URL `https://api.assemblyai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-temporary-streaming-token.md) for the provider-specific parameters and requirements.

