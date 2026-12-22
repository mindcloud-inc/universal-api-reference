# MQTT: List MQTT Client Subscriptions

Retrieves subscriptions for an MQTT client in HiveMQ Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-client-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MQTT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-client-subscriptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-client-subscriptions/run', {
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
      "_links": {
        "next": "https://example.com"
      },
      "items": [
        {
          "noLocal": true,
          "qos": "string",
          "retainAsPublished": true,
          "retainHandling": "string",
          "subscriptionIdentifier": 1,
          "topicFilter": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.next` | string |  |
| `items[].noLocal` | boolean |  |
| `items[].qos` | string |  |
| `items[].retainAsPublished` | boolean |  |
| `items[].retainHandling` | string |  |
| `items[].subscriptionIdentifier` | number |  |
| `items[].topicFilter` | string |  |

## Native endpoint

Through the native MQTT API, this operation is `GET /mqtt/clients/:clientId/subscriptions` (base URL `https://api.a03.euc1.aws.hivemq.cloud/api/v2/orgs/q1zjbn/clusters/8a3176f6-5ba5-46f8-a7be-09c8032cefcd`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mqtt-client-subscriptions.md) for the provider-specific parameters and requirements.

