# ExpertTexting: Check Message Status

Retrieves message status from ExpertTexting by message ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/expertTexting/actions/check-message-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ExpertTexting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expertTexting/actions/check-message-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expertTexting/actions/check-message-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | ExpertTexting message ID to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveryStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveryStatus` | string | Delivery status returned by ExpertTexting for the target message ID. |

## Native endpoint

Through the native ExpertTexting API, this operation is `GET /ExptRestApi/sms/json/Message/Status` (base URL `https://www.experttexting.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-message-status.md) for the provider-specific parameters and requirements.

