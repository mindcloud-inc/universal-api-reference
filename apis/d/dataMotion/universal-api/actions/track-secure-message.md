# DataMotion: Track Secure Message

Retrieves secure message tracking details from DataMotion.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/track-secure-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataMotion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/track-secure-message/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/track-secure-message/run', {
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
| `transactionId` | string | yes | Transaction ID of the secure message to track. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Attachments": [
        {}
      ],
      "Cost": 1,
      "ExpirationDate": "2026-05-07T12:00:00.000Z",
      "MessageId": 1,
      "MessageSize": 1,
      "SecurityEnvelope": {},
      "Subject": "string",
      "Tracking": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Attachments` | array<object> | Attachment tracking metadata. |
| `Cost` | number | Total transaction cost. |
| `ExpirationDate` | date | Message expiration date/time. |
| `MessageId` | number | Message identifier. |
| `MessageSize` | number | Message size in bytes. |
| `SecurityEnvelope` | object | Message security envelope object. |
| `Subject` | string | Message subject. |
| `Tracking` | array<object> | Recipient tracking entries. |

## Native endpoint

Through the native DataMotion API, this operation is `GET /v1.2/:transactionId/Track` (base URL `https://api.datamotion.com/SecureMessageDelivery`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-secure-message.md) for the provider-specific parameters and requirements.

