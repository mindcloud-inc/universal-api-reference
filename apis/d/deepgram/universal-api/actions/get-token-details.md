# Deepgram: Get Token Details

Retrieves API token details from Deepgram.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-token-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepgram `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-token-details/run', {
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
      "accessor": "string",
      "accessorGeneration": 1,
      "created": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "scopes": [
        "string"
      ],
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessor` | string |  |
| `accessorGeneration` | number |  |
| `created` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `scopes` | array<string> |  |
| `subject` | string |  |

## Native endpoint

Through the native Deepgram API, this operation is `GET /v1/auth/token` (base URL `https://api.deepgram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-details.md) for the provider-specific parameters and requirements.

