# LabsMobile: Send Certified SMS

Sends a certified SMS message with LabsMobile.

```
POST https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/send-certified-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LabsMobile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/send-certified-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crt": "string",
    "message": "string",
    "recipient[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/send-certified-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crt": "string",
      "message": "string",
      "recipient[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crt` | string | yes | Email address that receives the certificate PDF. |
| `message` | string | yes | Certified SMS body text. |
| `recipient[]` | array<object> | yes | Recipient array containing msisdn objects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "message": "string",
      "subid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `message` | string |  |
| `subid` | string |  |

## Native endpoint

Through the native LabsMobile API, this operation is `POST /json/send` (base URL `https://api.labsmobile.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-certified-sms.md) for the provider-specific parameters and requirements.

