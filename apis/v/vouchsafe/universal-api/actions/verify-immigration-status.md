# Vouchsafe: Verify Immigration Status

Verifies immigration status with a UK eVisa in Vouchsafe.

```
POST https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/verify-immigration-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vouchsafe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/verify-immigration-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payload.reason": "string",
    "payload.jobTitle": "string",
    "payload.companyName": "Ava Chen",
    "payload.dateOfBirth": "string",
    "payload.shareCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/verify-immigration-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payload.reason": "string",
      "payload.jobTitle": "string",
      "payload.companyName": "Ava Chen",
      "payload.dateOfBirth": "string",
      "payload.shareCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payload` | object | no | The immigration status verification payload. |
| `payload.reason` | string | yes | Reason for the verification. |
| `payload.jobTitle` | string | yes | Job title of the person being verified. |
| `payload.companyName` | string | yes | Name of the company requesting the verification. |
| `payload.dateOfBirth` | string | yes | Date of birth in YYYY-MM-DD or ISO 8601 format. |
| `payload.shareCode` | string | yes | The 9-character share code from the UK Home Office. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vouchsafe API returns.

## Native endpoint

Through the native Vouchsafe API, this operation is `POST /verify/evisa` (base URL `https://app.vouchsafe.id/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-immigration-status.md) for the provider-specific parameters and requirements.

