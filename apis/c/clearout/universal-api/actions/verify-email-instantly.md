# Clearout: Verify Email Instantly

Retrieves instant email verification results from Clearout.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearout/actions/verify-email-instantly/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clearout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/verify-email-instantly/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/verify-email-instantly/run', {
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
| `email` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeout` | number | no | Request wait time (in milliseconds), Maximum allowed wait time should not exceed 180,000 milliseconds Default: `130000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounceType": "string",
      "detailInfo": {
        "account": "string",
        "domain": "string"
      },
      "disposable": "string",
      "emailAddress": "ava@example.com",
      "free": "string",
      "gibberish": "string",
      "profile": "string",
      "role": "string",
      "safeToSend": "string",
      "status": "string",
      "subStatus": {
        "code": 1,
        "desc": "string"
      },
      "suggestedEmailAddress": "ava@example.com",
      "timeTaken": 1,
      "verifiedOn": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceType` | string |  |
| `detailInfo` | object |  |
| `detailInfo.account` | string |  |
| `detailInfo.domain` | string |  |
| `disposable` | string |  |
| `emailAddress` | string |  |
| `free` | string |  |
| `gibberish` | string |  |
| `profile` | string |  |
| `role` | string |  |
| `safeToSend` | string |  |
| `status` | string |  |
| `subStatus` | object |  |
| `subStatus.code` | number |  |
| `subStatus.desc` | string |  |
| `suggestedEmailAddress` | string |  |
| `timeTaken` | number |  |
| `verifiedOn` | string |  |

## Native endpoint

Through the native Clearout API, this operation is `POST /email_verify/instant` (base URL `https://api.clearout.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-instantly.md) for the provider-specific parameters and requirements.

