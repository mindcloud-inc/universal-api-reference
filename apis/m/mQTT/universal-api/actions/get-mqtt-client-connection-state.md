# MQTT: Get MQTT Client Connection State

Retrieves an MQTT client's connection state from HiveMQ Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/get-mqtt-client-connection-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MQTT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/get-mqtt-client-connection-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/get-mqtt-client-connection-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | MQTT client identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connection": {
        "connected": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connection.connected` | boolean |  |

## Native endpoint

Through the native MQTT API, this operation is `GET /mqtt/clients/:clientId/connection` (base URL `https://api.a03.euc1.aws.hivemq.cloud/api/v2/orgs/q1zjbn/clusters/8a3176f6-5ba5-46f8-a7be-09c8032cefcd`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mqtt-client-connection-state.md) for the provider-specific parameters and requirements.

