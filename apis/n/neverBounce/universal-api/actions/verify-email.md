# NeverBounce: Verify Email

Verifies an email address in NeverBounce.

```
POST https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NeverBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/verify-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to verify. |
| `addressInfo` | boolean | no | Include parsed address details in the verification response. |
| `creditsInfo` | boolean | no | Include credit usage details in the verification response. |
| `timeout` | number | no | Maximum verification time before returning an unknown result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "executionTime": 1,
      "flags": [
        "string"
      ],
      "result": "string",
      "status": "string",
      "suggestedCorrection": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `executionTime` | number |  |
| `flags` | array<string> |  |
| `result` | string |  |
| `status` | string |  |
| `suggestedCorrection` | string |  |

## Native endpoint

Through the native NeverBounce API, this operation is `GET /single/check` (base URL `https://api.neverbounce.com/v4.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

