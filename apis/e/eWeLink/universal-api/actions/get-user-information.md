# eWeLink: Get User Information

Retrieves user information from eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-user-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-user-information/run', {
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
      "region": "string",
      "user": {
        "accountLevel": 1,
        "apikey": "string",
        "countryCode": "string",
        "email": "ava@example.com",
        "ipCountry": "string",
        "levelExpiredAt": 1,
        "nickname": "Ava Chen",
        "phoneNumber": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `region` | string |  |
| `user.accountLevel` | number |  |
| `user.apikey` | string |  |
| `user.countryCode` | string |  |
| `user.email` | string |  |
| `user.ipCountry` | string |  |
| `user.levelExpiredAt` | number |  |
| `user.nickname` | string |  |
| `user.phoneNumber` | string |  |

## Native endpoint

Through the native eWeLink API, this operation is `GET /v2/user/profile` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-information.md) for the provider-specific parameters and requirements.

