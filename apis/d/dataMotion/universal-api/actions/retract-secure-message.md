# DataMotion: Retract Secure Message

Retracts a previously sent secure message in DataMotion.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/retract-secure-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataMotion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/retract-secure-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/retract-secure-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | string | yes | Transaction ID of the secure message to retract. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | True when DataMotion accepts the retraction request. |

## Native endpoint

Through the native DataMotion API, this operation is `DELETE /v1.2/:transactionId/Retract` (base URL `https://api.datamotion.com/SecureMessageDelivery`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retract-secure-message.md) for the provider-specific parameters and requirements.

