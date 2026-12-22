# Cryotos: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run', {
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
      "activated": true,
      "authorities": [
        "string"
      ],
      "communicationEmail": "ava@example.com",
      "companyId": 1,
      "countryCode": "string",
      "dateFormat": "string",
      "dateTimeFormat": "string",
      "designation": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "langKey": "string",
      "lastName": "Chen",
      "mobilePhone": "string",
      "passwordExpired": true,
      "roleName": "Ava Chen",
      "tenantId": "string",
      "userGroupIds": [
        1
      ],
      "userGroupNames": [
        "Ava Chen"
      ],
      "workflowType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activated` | boolean |  |
| `authorities` | array<string> |  |
| `communicationEmail` | string |  |
| `companyId` | number |  |
| `countryCode` | string |  |
| `dateFormat` | string |  |
| `dateTimeFormat` | string |  |
| `designation` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `langKey` | string |  |
| `lastName` | string |  |
| `mobilePhone` | string |  |
| `passwordExpired` | boolean |  |
| `roleName` | string |  |
| `tenantId` | string |  |
| `userGroupIds` | array<number> |  |
| `userGroupNames` | array<string> |  |
| `workflowType` | string |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/account` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

