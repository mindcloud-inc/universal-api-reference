# turboSMTP: Get User Details

Retrieves your turboSMTP user account details.

```
POST https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/get-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a turboSMTP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/get-user-details/run', {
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
      "accountID": 1,
      "active": true,
      "city": "string",
      "companyName": "Ava Chen",
      "country": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "gateway": "string",
      "id": 1,
      "lastName": "Chen",
      "phone_number": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountID` | number |  |
| `active` | boolean |  |
| `city` | string |  |
| `companyName` | string |  |
| `country` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `gateway` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `phone_number` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native turboSMTP API, this operation is `GET /user` (base URL `https://pro.api.serversmtp.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-details.md) for the provider-specific parameters and requirements.

