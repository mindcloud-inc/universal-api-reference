# TopMessage: Verify Message Code

Verifies a message code by recipient number in TopMessage.

```
POST https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/verify-message-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TopMessage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/verify-message-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "to": "string",
    "code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/verify-message-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "to": "string",
      "code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `to` | string | yes | The recipient phone number in international format. |
| `code` | string | yes | The verification code to validate. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expired` | boolean | no | When true, include expired verification codes in the lookup. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | The messages that match the verification-code lookup. |
| `pagination` | object | TopMessage pagination metadata when available. |

## Native endpoint

Through the native TopMessage API, this operation is `GET /v1/messages` (base URL `https://api.topmessage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-message-code.md) for the provider-specific parameters and requirements.

