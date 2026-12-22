# Reteach: Get Customer



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerIdentifier": "2bf64377-4a26-4439-9c69-323b9111ea70"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerIdentifier": "2bf64377-4a26-4439-9c69-323b9111ea70"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerIdentifier` | string | yes | The customer id, email, username, or externalId. Default: `2bf64377-4a26-4439-9c69-323b9111ea70`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticationMethod": "string",
      "birthDate": "string",
      "company": "string",
      "department": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "expiredNotificationMail": "string",
      "externalId": "string",
      "firstName": "Ava",
      "gender": "string",
      "id": "string",
      "language": "string",
      "lastLoginAt": "string",
      "lastName": "Chen",
      "location": "string",
      "manager": {},
      "managerId": "string",
      "note": "string",
      "position": "string",
      "registeredAt": "string",
      "setActiveAt": "string",
      "setInactiveAt": "string",
      "source": "string",
      "status": "string",
      "tags": [
        {}
      ],
      "team": "string",
      "timezone": "string",
      "userName": "Ava Chen",
      "userType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationMethod` | string |  |
| `birthDate` | string |  |
| `company` | string |  |
| `department` | string |  |
| `displayName` | string |  |
| `email` | string |  |
| `expiredNotificationMail` | string |  |
| `externalId` | string |  |
| `firstName` | string |  |
| `gender` | string |  |
| `id` | string |  |
| `language` | string |  |
| `lastLoginAt` | string |  |
| `lastName` | string |  |
| `location` | string |  |
| `manager` | object |  |
| `managerId` | string |  |
| `note` | string |  |
| `position` | string |  |
| `registeredAt` | string |  |
| `setActiveAt` | string |  |
| `setInactiveAt` | string |  |
| `source` | string |  |
| `status` | string |  |
| `tags` | array<object> |  |
| `team` | string |  |
| `timezone` | string |  |
| `userName` | string |  |
| `userType` | string |  |

## Native endpoint

Through the native Reteach API, this operation is `GET /customer/{customerIdentifier}` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

