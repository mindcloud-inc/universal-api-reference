# Moco: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moco `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-projects/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | no |  |
| `createdFrom` | date | no |  |
| `createdTo` | date | no |  |
| `customProperties` | object | no |  |
| `dealId` | string | no |  |
| `identifier` | string | no |  |
| `ids` | string | no |  |
| `includeArchived` | boolean | no |  |
| `includeCompany` | boolean | no |  |
| `leaderId` | string | no |  |
| `projectGroupId` | string | no |  |
| `retainer` | boolean | no |  |
| `tags` | string | no |  |
| `updatedAfter` | date | no |  |
| `updatedFrom` | date | no |  |
| `updatedTo` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "archivedOn": {},
      "billable": true,
      "billingAddress": "string",
      "billingContact": {},
      "billingEmailCc": {},
      "billingEmailTo": {},
      "billingNotes": "string",
      "billingVariant": "string",
      "budget": {},
      "budgetExpenses": 1,
      "budgetMonthly": {},
      "coLeader": {},
      "color": "string",
      "contact": {},
      "contracts": [
        [
          {}
        ]
      ],
      "createdAt": "string",
      "currency": "string",
      "customer": {
        "id": 1,
        "name": "Ava Chen"
      },
      "customerReportUrl": {},
      "customProperties": {},
      "deal": {},
      "finishDate": "string",
      "fixedPrice": true,
      "hourlyRate": 1,
      "id": 1,
      "identifier": "string",
      "info": "string",
      "labels": [
        [
          "string"
        ]
      ],
      "leader": {
        "firstname": "Ava",
        "id": 1,
        "lastname": "Chen"
      },
      "name": "Ava Chen",
      "projectGroup": {},
      "retainer": true,
      "retainerBillingDate": 1,
      "retainerBillingDescription": {},
      "retainerBillingTitle": {},
      "secondaryContact": {},
      "settingIncludeTimeReport": true,
      "startDate": {},
      "tags": [
        [
          "string"
        ]
      ],
      "tasks": [
        [
          {}
        ]
      ],
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `archivedOn` | object |  |
| `billable` | boolean |  |
| `billingAddress` | string |  |
| `billingContact` | object |  |
| `billingEmailCc` | object |  |
| `billingEmailTo` | object |  |
| `billingNotes` | string |  |
| `billingVariant` | string |  |
| `budget` | object |  |
| `budgetExpenses` | number |  |
| `budgetMonthly` | object |  |
| `coLeader` | object |  |
| `color` | string |  |
| `contact` | object |  |
| `contracts[]` | array<object> |  |
| `contracts[].active` | boolean |  |
| `contracts[].billable` | boolean |  |
| `contracts[].budget` | object |  |
| `contracts[].firstname` | string |  |
| `contracts[].hourlyRate` | number |  |
| `contracts[].id` | number |  |
| `contracts[].lastname` | string |  |
| `contracts[].userId` | number |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `customer.id` | number |  |
| `customer.name` | string |  |
| `customerReportUrl` | object |  |
| `customProperties` | object |  |
| `deal` | object |  |
| `finishDate` | string |  |
| `fixedPrice` | boolean |  |
| `hourlyRate` | number |  |
| `id` | number |  |
| `identifier` | string |  |
| `info` | string |  |
| `labels[]` | array<string> |  |
| `leader` | object |  |
| `leader.firstname` | string |  |
| `leader.id` | number |  |
| `leader.lastname` | string |  |
| `name` | string |  |
| `projectGroup` | object |  |
| `retainer` | boolean |  |
| `retainerBillingDate` | number |  |
| `retainerBillingDescription` | object |  |
| `retainerBillingTitle` | object |  |
| `secondaryContact` | object |  |
| `settingIncludeTimeReport` | boolean |  |
| `startDate` | object |  |
| `tags[]` | array<string> |  |
| `tasks[]` | array<object> |  |
| `tasks[].active` | boolean |  |
| `tasks[].billable` | boolean |  |
| `tasks[].budget` | object |  |
| `tasks[].description` | object |  |
| `tasks[].hourlyRate` | number |  |
| `tasks[].id` | number |  |
| `tasks[].name` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Moco API, this operation is `GET /projects` (base URL `https://{{credentials.domain}}.mocoapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

