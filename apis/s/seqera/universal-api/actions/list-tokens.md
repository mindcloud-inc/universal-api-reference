# Seqera: List Tokens

Retrieves API access tokens from Seqera.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-tokens/run', {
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
      "tokens": [
        {
          "basicAuth": "string",
          "dateCreated": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "lastUsed": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "token": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tokens` | array<object> | Personal access tokens visible to the authenticated user. |
| `tokens[].basicAuth` | string | Basic auth marker, when present. |
| `tokens[].dateCreated` | date | Timestamp when the token was created. |
| `tokens[].id` | number | Token ID. |
| `tokens[].lastUsed` | date | Timestamp of last token use. |
| `tokens[].name` | string | Token name. |
| `tokens[].token` | string | Token secret value, when returned by the provider. |

## Native endpoint

Through the native Seqera API, this operation is `GET /tokens` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tokens.md) for the provider-specific parameters and requirements.

