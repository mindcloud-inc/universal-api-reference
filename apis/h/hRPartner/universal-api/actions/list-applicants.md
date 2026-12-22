# HR Partner: List Applicants



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-applicants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-applicants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-applicants/run', {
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
      "email": "ava@example.com",
      "firstNames": "Ava",
      "fullName": "Ava Chen",
      "id": "string",
      "lastName": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `firstNames` | string |  |
| `fullName` | string |  |
| `id` | string |  |
| `lastName` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /applicants` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-applicants.md) for the provider-specific parameters and requirements.

