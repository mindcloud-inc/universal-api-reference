# Handelsregister AI: Revoke API Token

Revokes an existing API token from Handelsregister AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/revoke-api-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handelsregister AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/revoke-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "16"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/revoke-api-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "16"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the API token to revoke. Example: `16`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "meta": {},
      "token_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider confirmation message. |
| `meta` | object | Provider metadata for the revoke request. |
| `token_name` | string | Name of the revoked token. |

## Native endpoint

Through the native Handelsregister AI API, this operation is `DELETE /auth/tokens/:id` (base URL `https://handelsregister.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/revoke-api-token.md) for the provider-specific parameters and requirements.

