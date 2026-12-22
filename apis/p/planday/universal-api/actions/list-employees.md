# Planday: List Employees

Retrieves a list of employees from Planday.

```
POST https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-employees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planday `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-employees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdFrom` | date | no |  |
| `createdTo` | date | no |  |
| `includeSecurityGroups` | boolean | no |  |
| `limit` | number | no |  |
| `modifiedFrom` | date | no |  |
| `modifiedTo` | date | no |  |
| `offset` | number | no |  |
| `searchQuery` | string | no |  |
| `special[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cellPhone": "string",
      "cellPhoneCountryCode": "string",
      "cellPhoneCountryPrefix": "string",
      "dateTimeCreated": "2026-05-07T12:00:00.000Z",
      "departments": [
        1
      ],
      "email": "ava@example.com",
      "employeeGroups": [
        1
      ],
      "employeeTypeId": 1,
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "phone": "string",
      "salaryIdentifier": "string",
      "securityGroups": [
        1
      ],
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cellPhone` | string |  |
| `cellPhoneCountryCode` | string |  |
| `cellPhoneCountryPrefix` | string |  |
| `dateTimeCreated` | date |  |
| `departments` | array<number> |  |
| `email` | string |  |
| `employeeGroups` | array<number> |  |
| `employeeTypeId` | number |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `phone` | string |  |
| `salaryIdentifier` | string |  |
| `securityGroups` | array<number> |  |
| `userName` | string |  |

## Native endpoint

Through the native Planday API, this operation is `GET /hr/v1.0/employees` (base URL `https://openapi.planday.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-employees.md) for the provider-specific parameters and requirements.

