# Morningmate: Get Employee

Retrieves an employee from Morningmate by user ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "apps@mindcloud.co"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "apps@mindcloud.co"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | Morningmate user ID Example: `apps@mindcloud.co`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cellPhoneNumber": "string",
      "companyPhoneNumber": "string",
      "divisionCode": "string",
      "divisionId": "string",
      "divisionName": "Ava Chen",
      "email": "ava@example.com",
      "fullname": "Ava Chen",
      "inttId": "string",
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
| `cellPhoneNumber` | string | Cell phone number |
| `companyPhoneNumber` | string | Company phone number |
| `divisionCode` | string | Division code |
| `divisionId` | string | Division ID |
| `divisionName` | string | Division name |
| `email` | string | Email address |
| `fullname` | string | Employee full name |
| `inttId` | string | Morningmate employee integration ID |
| `responsibility` | string | Employee responsibility or role |
| `userId` | string | Morningmate user ID |

## Native endpoint

Through the native Morningmate API, this operation is `GET /v1/employees/[:userId]` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee.md) for the provider-specific parameters and requirements.

