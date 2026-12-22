# SendSafely: Update Recipient



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/update-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/update-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/update-recipient/run', {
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
      "approvalRequired": true,
      "checkForPublicKeys": true,
      "email": "ava@example.com",
      "fullName": "Ava Chen",
      "isPackageOwner": true,
      "phonenumbers": [
        {}
      ],
      "recipientId": "string",
      "response": "string",
      "roleName": "Ava Chen",
      "smsAuth": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvalRequired` | boolean |  |
| `checkForPublicKeys` | boolean |  |
| `email` | string |  |
| `fullName` | string |  |
| `isPackageOwner` | boolean |  |
| `phonenumbers` | array<object> |  |
| `recipientId` | string |  |
| `response` | string |  |
| `roleName` | string |  |
| `smsAuth` | boolean |  |

## Native endpoint

Through the native SendSafely API, this operation is `POST /package/:packageId/recipient/:recipientId/` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-recipient.md) for the provider-specific parameters and requirements.

