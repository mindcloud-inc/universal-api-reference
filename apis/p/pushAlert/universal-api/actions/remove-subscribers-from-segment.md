# PushAlert: Remove Subscribers From Segment



```
POST https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/remove-subscribers-from-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PushAlert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/remove-subscribers-from-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segId": "string",
    "subscribers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/remove-subscribers-from-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segId": "string",
      "subscribers": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segId` | string | yes | PushAlert segment ID. |
| `subscribers` | string | yes | JSON array string of subscriber IDs to remove from the segment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "msg": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string | Provider message returned for the segment remove request. |
| `success` | boolean | Whether removing subscribers from the segment succeeded. |

## Native endpoint

Through the native PushAlert API, this operation is `POST /rest/v2/web-push/segment/:segId/remove` (base URL `https://api.pushalert.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-subscribers-from-segment.md) for the provider-specific parameters and requirements.

