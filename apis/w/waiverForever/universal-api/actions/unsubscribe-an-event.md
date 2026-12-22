# WaiverForever: Unsubscribe an Event

Deletes a webhook subscription from WaiverForever.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/unsubscribe-an-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/unsubscribe-an-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/unsubscribe-an-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | string | yes | Webhook subscription identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "msg": "string",
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string | Provider response message. |
| `result` | boolean | Whether the unsubscribe request succeeded. |

## Native endpoint

Through the native WaiverForever API, this operation is `DELETE /openapi/v1/webhooks/:subscription_id/` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-an-event.md) for the provider-specific parameters and requirements.

