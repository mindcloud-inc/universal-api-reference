# Morningmate: Get Employee v2

Retrieves an employee from Morningmate's v2 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyPhoneNumber": "string",
      "divisionCode": "string",
      "divisionName": "Ava Chen",
      "email": "ava@example.com",
      "institutionId": "string",
      "isActive": true,
      "name": "Ava Chen",
      "phoneNumber": "string",
      "responsibility": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyPhoneNumber` | string | Company phone number. |
| `divisionCode` | string | Division code. |
| `divisionName` | string | Division name. |
| `email` | string | Email address. |
| `institutionId` | string | Institution identifier. |
| `isActive` | boolean | Whether the employee is active. |
| `name` | string | Display name. |
| `phoneNumber` | string | Phone number. |
| `responsibility` | string | Responsibility or role. |
| `userId` | string | Morningmate user identifier. |

## Native endpoint

Through the native Morningmate API, this operation is `GET /v2/employees/[:userId]` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-v2.md) for the provider-specific parameters and requirements.

