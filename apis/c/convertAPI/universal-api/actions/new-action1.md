# ConvertAPI: Get User Info



```
POST https://connect.mindcloud.co/v2/universal/apps/convertAPI/actions/new-action1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConvertAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertAPI/actions/new-action1/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertAPI/actions/new-action1/run', {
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
      "active": true,
      "apiKey": 1,
      "conversionsConsumed": 1,
      "conversionsTotal": 1,
      "email": "ava@example.com",
      "fullName": "Ava Chen",
      "secondsLeft": 1,
      "secret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `apiKey` | number |  |
| `conversionsConsumed` | number |  |
| `conversionsTotal` | number |  |
| `email` | string |  |
| `fullName` | string |  |
| `secondsLeft` | number |  |
| `secret` | string |  |

## Native endpoint

Through the native ConvertAPI API, this operation is `GET /user` (base URL `https://v2.convertapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/new-action1.md) for the provider-specific parameters and requirements.

