# Perplexity: Revoke Auth Token

Revokes an auth token in Perplexity.

```
POST https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/revoke-auth-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Perplexity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/revoke-auth-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "pplx-1234567890abcdef"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/revoke-auth-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authToken": "pplx-1234567890abcdef"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authToken` | string | yes | Example: `pplx-1234567890abcdef`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Perplexity API returns.

## Native endpoint

Through the native Perplexity API, this operation is `POST /revoke_auth_token` (base URL `https://api.perplexity.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/revoke-auth-token.md) for the provider-specific parameters and requirements.

