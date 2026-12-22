# SignalWire: List Call Flow Versions

Retrieves call flow versions from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-call-flow-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-call-flow-versions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-call-flow-versions/run', {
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
| `id` | string | yes | The unique identifier of the Call Flow. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "flow_data": "string",
      "id": "string",
      "relayml": "string",
      "updated_at": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | The creation timestamp. |
| `flow_data` | string | Call Flow data structure |
| `id` | string | The unique identifier of the version. |
| `relayml` | string | SWML document for this version |
| `updated_at` | string | The last update timestamp. |
| `version` | string | The version number. |

## Native endpoint

Through the native SignalWire API, this operation is `GET /fabric/resources/call_flow/{id}/versions` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-call-flow-versions.md) for the provider-specific parameters and requirements.

