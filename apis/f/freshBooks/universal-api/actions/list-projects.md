# FreshBooks: List Projects

Retrieves projects from FreshBooks for a business.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreshBooks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    },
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
| `businessId` | string | yes | FreshBooks business ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "billedAmount": "string",
      "billedStatus": "string",
      "billingMethod": "string",
      "budget": 1,
      "clientId": 1,
      "complete": true,
      "createdAt": "string",
      "description": "string",
      "dueDate": "string",
      "expenseMarkup": "string",
      "fixedPrice": "string",
      "group": {},
      "groupId": 1,
      "id": 1,
      "internal": true,
      "loggedDuration": 1,
      "projectManagerId": 1,
      "projectType": "string",
      "rate": "string",
      "retainerId": 1,
      "sample": true,
      "serviceEstimateType": "string",
      "services": [
        {}
      ],
      "title": "string",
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
| `billedAmount` | string |  |
| `billedStatus` | string |  |
| `billingMethod` | string |  |
| `budget` | number |  |
| `clientId` | number |  |
| `complete` | boolean |  |
| `createdAt` | string |  |
| `description` | string |  |
| `dueDate` | string |  |
| `expenseMarkup` | string |  |
| `fixedPrice` | string |  |
| `group` | object |  |
| `groupId` | number |  |
| `id` | number |  |
| `internal` | boolean |  |
| `loggedDuration` | number |  |
| `projectManagerId` | number |  |
| `projectType` | string |  |
| `rate` | string |  |
| `retainerId` | number |  |
| `sample` | boolean |  |
| `serviceEstimateType` | string |  |
| `services` | array<object> |  |
| `title` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native FreshBooks API, this operation is `GET /projects/business/:businessId/projects` (base URL `https://api.freshbooks.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

