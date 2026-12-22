# PhantomBuster: Get Agent Output

Retrieves agent output from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent-output/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent-output/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent-output/run', {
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
| `fromOutputPos` | number | no |  |
| `id` | string | yes | The PhantomBuster agent ID whose latest output you want. |
| `prevContainerId` | string | no |  |
| `prevRuntimeEventIndex` | number | no |  |
| `prevStatus` | list | no | One of: `finished`, `launch error`, `never launched`, `running`, `starting`, `unknown`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canSoftAbort": true,
      "isAgentRunning": true,
      "outputPos": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canSoftAbort` | boolean |  |
| `isAgentRunning` | boolean |  |
| `outputPos` | number |  |
| `status` | string |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /agents/fetch-output` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-output.md) for the provider-specific parameters and requirements.

