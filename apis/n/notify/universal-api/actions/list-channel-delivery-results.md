# Notify: List Channel Delivery Results

Retrieves channel delivery results from Notify.

```
POST https://connect.mindcloud.co/v2/universal/apps/notify/actions/list-channel-delivery-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notify/actions/list-channel-delivery-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notify/actions/list-channel-delivery-results/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | no | A Notify channel token or ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel_page": "string",
      "channelId": "string",
      "endpoint": "string",
      "messages": [
        {}
      ],
      "pubKey": "string",
      "time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel_page` | string | The browser subscription page URL for the channel. |
| `channelId` | string | The Notify channel identifier. |
| `endpoint` | string | The channel endpoint URL used to send notifications. |
| `messages` | array<object> | The most recent messages for the channel. |
| `pubKey` | string | The VAPID public key used for browser subscriptions. |
| `time` | string | Provider time marker returned by the channel info response. |

## Native endpoint

Through the native Notify API, this operation is `GET /:channelId/json` (base URL `https://notify.run`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-delivery-results.md) for the provider-specific parameters and requirements.

