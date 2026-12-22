# TeleSign: Get Voice Verify Transaction Status



```
POST https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-voice-verify-transaction-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeleSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-voice-verify-transaction-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-voice-verify-transaction-status/run', {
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
      "additional_info": {
        "message_parts_count": 1
      },
      "errors": [
        {}
      ],
      "reference_id": "string",
      "status": {
        "code": 1,
        "description": "string",
        "updated_on": "string"
      },
      "sub_resource": "string",
      "verify": {
        "code_entered": "string",
        "code_state": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additional_info.message_parts_count` | number | Number of message parts in the verification message. |
| `errors` | array<object> | Errors returned by TeleSign. |
| `reference_id` | string | Verification transaction reference ID. |
| `status.code` | number | Provider status code. |
| `status.description` | string | Provider status description. |
| `status.updated_on` | string | Timestamp when status was last updated. |
| `sub_resource` | string | TeleSign verification sub-resource. |
| `verify.code_entered` | string | Verification code entered, when available. |
| `verify.code_state` | string | Verification code state. |

## Native endpoint

Through the native TeleSign API, this operation is `GET /v1/verify/{reference_id}` (base URL `https://rest-ww.telesign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-voice-verify-transaction-status.md) for the provider-specific parameters and requirements.

