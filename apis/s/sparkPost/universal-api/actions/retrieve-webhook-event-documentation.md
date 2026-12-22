# SparkPost: Retrieve Webhook Event Documentation



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-webhook-event-documentation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-webhook-event-documentation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-webhook-event-documentation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "abTestEvent": {},
      "ingestEvent": {},
      "messageEvent": {},
      "relayEvent": {},
      "trackEvent": {},
      "unsubscribeEvent": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abTestEvent` | object |  |
| `ingestEvent` | object |  |
| `messageEvent` | object |  |
| `relayEvent` | object |  |
| `trackEvent` | object |  |
| `unsubscribeEvent` | object |  |

## Native endpoint

Through the native SparkPost API, this operation is `GET /webhooks/events/documentation` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-webhook-event-documentation.md) for the provider-specific parameters and requirements.

