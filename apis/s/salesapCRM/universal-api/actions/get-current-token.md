# SalesapCRM: Get Current Token

Retrieves the current token details from SalesapCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesapCRM/actions/get-current-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesapCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesapCRM/actions/get-current-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesapCRM/actions/get-current-token/run', {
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
      "attributes": {
        "created-at": "2026-05-07T12:00:00.000Z",
        "options": {},
        "scopes": [
          "string"
        ],
        "token": "string",
        "updated-at": "2026-05-07T12:00:00.000Z",
        "user-id": 1
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.created-at` | date | Creation timestamp. |
| `attributes.options` | object | Marketplace application options associated with the token. |
| `attributes.scopes` | array<string> | Scopes associated with the token. |
| `attributes.token` | string | API token value returned by SalesapCRM; treated as sensitive. |
| `attributes.updated-at` | date | Update timestamp. |
| `attributes.user-id` | number | SalesapCRM user ID that owns the token. |
| `id` | string | Token record ID. |
| `type` | string | JSON API resource type. |

## Native endpoint

Through the native SalesapCRM API, this operation is `GET /current-token` (base URL `https://app.salesap.ru/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-token.md) for the provider-specific parameters and requirements.

