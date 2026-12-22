# Testlify: List Access Tokens

Retrieves Testlify access tokens with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-access-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-access-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-access-tokens/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Search text for access tokens. |
| `createdBy` | string | no | Filter by creator. |
| `status` | string | no | Filter by token status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "createdBy": "string",
      "expiration": "string",
      "id": "string",
      "lastUsed": "string",
      "modified": "string",
      "note": "string",
      "orgId": "string",
      "status": "string",
      "workspaceUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `createdBy` | string |  |
| `expiration` | string |  |
| `id` | string |  |
| `lastUsed` | string |  |
| `modified` | string |  |
| `note` | string |  |
| `orgId` | string |  |
| `status` | string |  |
| `workspaceUrl` | string |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/workspace/accesstokens` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-access-tokens.md) for the provider-specific parameters and requirements.

