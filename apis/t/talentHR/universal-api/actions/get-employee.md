# TalentHR: Get Employee

Retrieves an employee from TalentHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employee": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employee": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employee` | number | yes | TalentHR employee ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeCycle": 1,
      "address": "string",
      "birthDate": "2026-05-07T12:00:00.000Z",
      "citizenship": "string",
      "city": "string",
      "country": "string",
      "customFields": [
        {}
      ],
      "defaultAvatar": true,
      "departmentId": 1,
      "departmentName": "Ava Chen",
      "divisionId": 1,
      "divisionName": "Ava Chen",
      "emergencyContact": {},
      "employeeNumber": "string",
      "gender": "string",
      "hireDate": "2026-05-07T12:00:00.000Z",
      "hireDateUtc": "string",
      "hirePacket": {},
      "id": 1,
      "isFutureRehire": true,
      "isTerminated": true,
      "jobTitleId": 1,
      "jobTitleName": "Ava Chen",
      "linkedInUrl": "https://example.com",
      "locationId": 1,
      "locationName": "Ava Chen",
      "maritalStatus": "string",
      "nationality": "string",
      "personalEmail": "ava@example.com",
      "photoUrl": "https://example.com",
      "postalCode": "string",
      "resizedPhotoUrl": "https://example.com",
      "seniority": {},
      "shortManager": {},
      "terminationDate": "2026-05-07T12:00:00.000Z",
      "terminationReason": "string",
      "user": {},
      "userRole": {},
      "workPhone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeCycle` | number |  |
| `address` | string |  |
| `birthDate` | date |  |
| `citizenship` | string |  |
| `city` | string |  |
| `country` | string |  |
| `customFields` | array<object> |  |
| `defaultAvatar` | boolean |  |
| `departmentId` | number |  |
| `departmentName` | string |  |
| `divisionId` | number |  |
| `divisionName` | string |  |
| `emergencyContact` | object |  |
| `employeeNumber` | string |  |
| `gender` | string |  |
| `hireDate` | date |  |
| `hireDateUtc` | string |  |
| `hirePacket` | object |  |
| `id` | number |  |
| `isFutureRehire` | boolean |  |
| `isTerminated` | boolean |  |
| `jobTitleId` | number |  |
| `jobTitleName` | string |  |
| `linkedInUrl` | string |  |
| `locationId` | number |  |
| `locationName` | string |  |
| `maritalStatus` | string |  |
| `nationality` | string |  |
| `personalEmail` | string |  |
| `photoUrl` | string |  |
| `postalCode` | string |  |
| `resizedPhotoUrl` | string |  |
| `seniority` | object |  |
| `shortManager` | object |  |
| `terminationDate` | date |  |
| `terminationReason` | string |  |
| `user` | object |  |
| `userRole` | object |  |
| `workPhone` | string |  |

## Native endpoint

Through the native TalentHR API, this operation is `GET /employees/:employee` (base URL `https://pubapi.talenthr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee.md) for the provider-specific parameters and requirements.

