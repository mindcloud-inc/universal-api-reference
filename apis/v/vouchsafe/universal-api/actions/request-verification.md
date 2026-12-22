# Vouchsafe: Request Verification

Creates a verification request in Vouchsafe.

```
POST https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/request-verification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vouchsafe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/request-verification/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/request-verification/run', {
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
| `email` | string | yes | The user's email address. |
| `expiresAt` | string | no | When the verification session expires as an ISO 8601 timestamp. |
| `externalId` | string | no | An identifier from your own systems. |
| `firstName` | string | no | The user's first name, if you have it. |
| `lastName` | string | no | The user's last name, if you have it. |
| `postcode` | string | no | The user's postcode, if you have it. |
| `redirectUrl` | string | no | A URL to send the user back to upon success. |
| `streetAddress` | string | no | The user's street address, if you have it. |
| `workflowId` | string | no | Which verification flow to use. |
| `dateOfBirth` | string | no | The user's date of birth in YYYY-MM-DD or ISO 8601 format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vouchsafe API returns.

## Native endpoint

Through the native Vouchsafe API, this operation is `POST /verifications` (base URL `https://app.vouchsafe.id/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-verification.md) for the provider-specific parameters and requirements.

