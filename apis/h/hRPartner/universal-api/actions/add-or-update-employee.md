# HR Partner: Add or Update Employee



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/add-or-update-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/add-or-update-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/add-or-update-employee/run', {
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
      "code": "string",
      "customData": {},
      "email": "ava@example.com",
      "employeeAddresses": [
        {}
      ],
      "employeeContacts": [
        {}
      ],
      "firstNames": "Ava",
      "fullName": "Ava Chen",
      "isActive": true,
      "lastName": "Chen",
      "tags": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `customData` | object |  |
| `email` | string |  |
| `employeeAddresses` | array<object> |  |
| `employeeContacts` | array<object> |  |
| `firstNames` | string |  |
| `fullName` | string |  |
| `isActive` | boolean |  |
| `lastName` | string |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native HR Partner API, this operation is `POST /employee` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-or-update-employee.md) for the provider-specific parameters and requirements.

