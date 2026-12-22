# EyeLevel.ai: Get Health Status

Retrieves a service health status from EyeLevel.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-health-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EyeLevel.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-health-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-health-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `service` | string | yes | The service name to inspect, such as search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "health": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `health` | object | Current health for the requested service. |

## Native endpoint

Through the native EyeLevel.ai API, this operation is `GET /health/:service` (base URL `https://api.groundx.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-health-status.md) for the provider-specific parameters and requirements.

