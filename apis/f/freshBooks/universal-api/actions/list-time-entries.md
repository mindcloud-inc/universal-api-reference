# FreshBooks: List Time Entries

Retrieves time entries from FreshBooks for a business.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-time-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreshBooks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-time-entries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-time-entries/run', {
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
      "billable": true,
      "billed": true,
      "clientId": 1,
      "createdAt": "string",
      "duration": 1,
      "id": 1,
      "identityId": 1,
      "internal": true,
      "isLogged": true,
      "localStartedAt": "string",
      "localTimezone": "string",
      "note": "string",
      "pendingClient": {},
      "pendingProject": {},
      "pendingTask": {},
      "projectId": 1,
      "retainerId": 1,
      "serviceId": 1,
      "startedAt": "string",
      "taskId": 1,
      "timer": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `billable` | boolean |  |
| `billed` | boolean |  |
| `clientId` | number |  |
| `createdAt` | string |  |
| `duration` | number |  |
| `id` | number |  |
| `identityId` | number |  |
| `internal` | boolean |  |
| `isLogged` | boolean |  |
| `localStartedAt` | string |  |
| `localTimezone` | string |  |
| `note` | string |  |
| `pendingClient` | object |  |
| `pendingProject` | object |  |
| `pendingTask` | object |  |
| `projectId` | number |  |
| `retainerId` | number |  |
| `serviceId` | number |  |
| `startedAt` | string |  |
| `taskId` | number |  |
| `timer` | object |  |

## Native endpoint

Through the native FreshBooks API, this operation is `GET /timetracking/business/:businessId/time_entries` (base URL `https://api.freshbooks.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-time-entries.md) for the provider-specific parameters and requirements.

