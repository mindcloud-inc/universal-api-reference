# ChurchStamp: Get User Details

Retrieves authenticated user details from ChurchStamp.

```
POST https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChurchStamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-user-details/run', {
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
      "creditsBalance": {},
      "emailAddress": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "subscriptionPlan": "string",
      "subscriptionStatus": "string",
      "vAddress": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsBalance` | object |  |
| `emailAddress` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `subscriptionPlan` | string |  |
| `subscriptionStatus` | string |  |
| `vAddress` | object |  |

## Native endpoint

Through the native ChurchStamp API, this operation is `GET /get-user` (base URL `https://v2.churchstamp.com/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-details.md) for the provider-specific parameters and requirements.

