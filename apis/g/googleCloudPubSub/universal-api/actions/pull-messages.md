# Google Cloud Pub/Sub: Pull Messages

Pulls messages from Google Cloud Pub/Sub.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/pull-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Pub/Sub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/pull-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscription": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/pull-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscription": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription` | string | yes | Required. The subscription from which messages should be pulled. Format is `projects/{project}/subscriptions/{sub}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "receivedMessages": [
        {
          "ackId": "string",
          "deliveryAttempt": 1,
          "message": {
            "data": "string",
            "messageId": "string",
            "orderingKey": "string",
            "publishTime": "string"
          }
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
| `receivedMessages[].ackId` | string |  |
| `receivedMessages[].deliveryAttempt` | number |  |
| `receivedMessages[].message.data` | string |  |
| `receivedMessages[].message.messageId` | string |  |
| `receivedMessages[].message.orderingKey` | string |  |
| `receivedMessages[].message.publishTime` | string |  |

## Native endpoint

Through the native Google Cloud Pub/Sub API, this operation is `POST /v1/:subscription:pull` (base URL `https://pubsub.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/pull-messages.md) for the provider-specific parameters and requirements.

