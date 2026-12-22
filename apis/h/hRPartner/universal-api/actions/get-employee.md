# HR Partner: Get Employee



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeeCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeeCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeCode` | string | yes | Employee code from HR Partner. |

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
      "id": 1,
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
| `id` | number |  |
| `isActive` | boolean |  |
| `lastName` | string |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /employee/:employeeCode` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee.md) for the provider-specific parameters and requirements.

