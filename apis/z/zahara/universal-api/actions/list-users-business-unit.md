# Zahara: List Users (Business Unit)

Retrieves users from a Zahara business unit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-users-business-unit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zahara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-users-business-unit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-users-business-unit/run', {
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
      "Email": "ava@example.com",
      "FirstName": "Ava",
      "JobTitle": "string",
      "LastName": "Chen",
      "UserId": 1,
      "UserName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Email` | string | User email address. |
| `FirstName` | string | User first name. |
| `JobTitle` | string | User job title. |
| `LastName` | string | User last name. |
| `UserId` | number | Zahara user ID. |
| `UserName` | string | Zahara username. |

## Native endpoint

Through the native Zahara API, this operation is `GET /api/{{credentials.businessUnitApiKey}}/User/GetAll` (base URL `https://api.myzahara.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users-business-unit.md) for the provider-specific parameters and requirements.

