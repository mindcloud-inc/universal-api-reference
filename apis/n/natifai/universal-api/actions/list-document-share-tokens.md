# Natif.ai: List Document Share Tokens

Retrieves document sharing tokens from Natif.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-document-share-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-document-share-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-document-share-tokens/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "document_id": "string",
      "expires_at": "2026-05-07T12:00:00.000Z",
      "issuer_user_id": "string",
      "last_used_at": "2026-05-07T12:00:00.000Z",
      "tenant_id": "string",
      "token": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_id` | string |  |
| `expires_at` | date |  |
| `issuer_user_id` | string |  |
| `last_used_at` | date |  |
| `tenant_id` | string |  |
| `token` | string | Share token value returned by Natif. |
| `uuid` | string | Sharing token ID. |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /share-tokens/documents` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-share-tokens.md) for the provider-specific parameters and requirements.

