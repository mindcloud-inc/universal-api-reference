# SARE: Get Subscriber Status By Email Hash

Retrieves subscriber status from SARE by email hash.

```
POST https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-status-by-email-hash/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SARE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-status-by-email-hash/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailHash": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-status-by-email-hash/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailHash": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailHash` | string | yes | MD5 hash for the subscriber email, derived from the SARE account salt and email value. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SARE API returns.

## Native endpoint

Through the native SARE API, this operation is `GET /email/status_hash/:emailHash` (base URL `https://s.enewsletter.pl/api/v1/{{credentials.uid}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber-status-by-email-hash.md) for the provider-specific parameters and requirements.

