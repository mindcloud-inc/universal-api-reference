# Hunter: Get Account Information



```
POST https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run', {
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
      "calls": {},
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "planLevel": 1,
      "planName": "Ava Chen",
      "requests": {},
      "resetDate": "string",
      "teamId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calls` | object |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `planLevel` | number |  |
| `planName` | string |  |
| `requests` | object |  |
| `resetDate` | string |  |
| `teamId` | number |  |

## Native endpoint

Through the native Hunter API, this operation is `GET /account` (base URL `https://api.hunter.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-information.md) for the provider-specific parameters and requirements.

