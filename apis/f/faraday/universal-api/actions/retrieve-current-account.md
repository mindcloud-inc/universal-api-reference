# Faraday: Retrieve Current Account

Retrieves the current account from Faraday.

```
POST https://connect.mindcloud.co/v2/universal/apps/faraday/actions/retrieve-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Faraday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/retrieve-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faraday/actions/retrieve-current-account/run', {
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
      "apiKey": "string",
      "createdAt": "string",
      "id": "string",
      "name": "Ava Chen",
      "parentAccountId": "string",
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKey` | string | Faraday API key returned by the provider. |
| `createdAt` | string | Creation timestamp. |
| `id` | string | Faraday account ID. |
| `name` | string | Account name. |
| `parentAccountId` | string | Parent account ID. |
| `status` | string | Account status. |
| `updatedAt` | string | Last update timestamp. |

## Native endpoint

Through the native Faraday API, this operation is `GET /accounts/current` (base URL `https://api.faraday.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-current-account.md) for the provider-specific parameters and requirements.

