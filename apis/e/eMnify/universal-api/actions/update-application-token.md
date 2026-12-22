# EMnify: Update Application Token

Updates an existing application token in EMnify.

```
POST https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/update-application-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EMnify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/update-application-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "Paste the auth_token from Retrieve Authentication Token",
    "applicationTokenId": "15701"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/update-application-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authToken": "Paste the auth_token from Retrieve Authentication Token",
      "applicationTokenId": "15701"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authToken` | string | yes | Auth token from Retrieve Authentication Token. Example: `Paste the auth_token from Retrieve Authentication Token`. |
| `applicationTokenId` | number | yes | Application token ID to update. Example: `15701`. |
| `description` | string | no | Updated token description. Example: `Updated by Codex Stage 3`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expiryDate` | string | no | Updated expiry date. Example: `2026-03-27`. |
| `ip` | string | no | Updated IP/CIDR restriction. Example: `203.0.113.0/24`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EMnify API returns.

## Native endpoint

Through the native EMnify API, this operation is `PATCH /application_token/:application_token_id` (base URL `https://cdn.emnify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-application-token.md) for the provider-specific parameters and requirements.

