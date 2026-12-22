# Maildroppa: Update Subscriber

Updates a subscriber in Maildroppa without changing the email.

```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gdprAgreement` | string | no | Text of GDPR agreement if applicable. |
| `subscriberId` | string | yes | UUID of the subscriber. |
| `subscriberStatus` | string | no | Subscriber's status. |
| `tags[]` | array | no | List of tag identifiers associated with the subscriber. |
| `values[]` | array | no | List of custom fields for the subscriber. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gdprAgreement": "string",
      "id": "string",
      "registeredAt": "string",
      "subscriberStatus": "string",
      "tags": [
        "string"
      ],
      "values": [
        {
          "id": "string",
          "personalizationTagName": "Ava Chen",
          "value": "string"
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
| `gdprAgreement` | string | Text of GDPR agreement if applicable. |
| `id` | string | Unique identifier of the subscriber. |
| `registeredAt` | string | Registration date/time of the subscriber. |
| `subscriberStatus` | string | Subscriber's status. |
| `tags` | array<string> | List of tag identifiers associated with the subscriber. |
| `values[].id` | string | Unique identifier for the field. |
| `values[].personalizationTagName` | string | Name of the personalization tag. |
| `values[].value` | string | Value corresponding to this field. |

## Native endpoint

Through the native Maildroppa API, this operation is `PUT /subscribers/{subscriberId}` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber.md) for the provider-specific parameters and requirements.

