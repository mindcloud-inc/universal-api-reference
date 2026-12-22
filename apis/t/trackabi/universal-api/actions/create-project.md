# Trackabi: Create Project

Creates a new project in Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "shortName": "Ava Chen",
    "currency": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "shortName": "Ava Chen",
      "currency": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `clientId` | number | no | Required if the client column is mandatory according to the timesheet settings. |
| `shortName` | string | yes |  |
| `description` | string | no |  |
| `startDate` | date | no |  |
| `endDate` | date | no |  |
| `hourlyRate` | number | no | Cost hourly rate (access-restricted). |
| `costHourlyRate` | number | no | Project currency rate (access-restricted). |
| `currency` | string | yes | Project currency. |
| `estimateUnits` | string | no | Estimate units of the project. |
| `notBillable` | number | no | Set to 1 or 0. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedMembers": [
        {
          "address": "string",
          "avatar": "string",
          "birthdate": "string",
          "education": "string",
          "email": "ava@example.com",
          "emergencyContact": "string",
          "emergencyPhone": "string",
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen",
          "notes": "string",
          "personalEmail": "ava@example.com",
          "phone": "string"
        }
      ],
      "client": {
        "address": "string",
        "contactPerson": "string",
        "costHourlyRate": 1,
        "currency": "string",
        "email": "ava@example.com",
        "hourlyRate": 1,
        "id": 1,
        "logo": "string",
        "name": "Ava Chen",
        "notes": "string",
        "phone": "string",
        "shortName": "Ava Chen"
      },
      "costHourlyRate": "https://example.com",
      "currency": "string",
      "description": "string",
      "endDate": "string",
      "estimateUnits": "string",
      "hourlyRate": 1,
      "id": 1,
      "name": "Ava Chen",
      "notBillable": 1,
      "shortName": "Ava Chen",
      "startDate": "string",
      "teams": [
        {
          "id": 1,
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedMembers[].address` | string |  |
| `assignedMembers[].avatar` | string |  |
| `assignedMembers[].birthdate` | string |  |
| `assignedMembers[].education` | string |  |
| `assignedMembers[].email` | string |  |
| `assignedMembers[].emergencyContact` | string |  |
| `assignedMembers[].emergencyPhone` | string |  |
| `assignedMembers[].firstName` | string |  |
| `assignedMembers[].id` | number |  |
| `assignedMembers[].lastName` | string |  |
| `assignedMembers[].notes` | string |  |
| `assignedMembers[].personalEmail` | string |  |
| `assignedMembers[].phone` | string |  |
| `client.address` | string |  |
| `client.contactPerson` | string |  |
| `client.costHourlyRate` | number |  |
| `client.currency` | string |  |
| `client.email` | string |  |
| `client.hourlyRate` | number |  |
| `client.id` | number |  |
| `client.logo` | string |  |
| `client.name` | string |  |
| `client.notes` | string |  |
| `client.phone` | string |  |
| `client.shortName` | string |  |
| `costHourlyRate` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `endDate` | string |  |
| `estimateUnits` | string |  |
| `hourlyRate` | number |  |
| `id` | number |  |
| `name` | string |  |
| `notBillable` | number |  |
| `shortName` | string |  |
| `startDate` | string |  |
| `teams[].id` | number |  |
| `teams[].name` | string |  |

## Native endpoint

Through the native Trackabi API, this operation is `POST /api/v1/projects` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

