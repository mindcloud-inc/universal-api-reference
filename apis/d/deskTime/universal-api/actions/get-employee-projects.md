# DeskTime: Get Employee Projects

Retrieves an employee's tracked projects from DeskTime for a date.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-employee-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeskTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-employee-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-employee-projects/run', {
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
| `id` | string | no | Employee ID. |
| `date` | string | no | Date in YYYY-MM-DD format. Example: `2026-03-24`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeProject": [
        {}
      ],
      "afterWorkTime": 1,
      "arrived": true,
      "atWorkTime": 1,
      "beforeWorkTime": 1,
      "desktimeTime": 1,
      "efficiency": 1,
      "email": "ava@example.com",
      "group": "string",
      "groupId": 1,
      "id": 1,
      "isOnline": true,
      "late": true,
      "left": true,
      "name": "Ava Chen",
      "notes": [
        {}
      ],
      "offlineTime": 1,
      "onlineTime": 1,
      "productiveTime": 1,
      "productivity": 1,
      "profileUrl": "https://example.com",
      "projects": [
        {}
      ],
      "timezone": "string",
      "work_ends": "string",
      "work_starts": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeProject` | array<object> |  |
| `afterWorkTime` | number |  |
| `arrived` | boolean |  |
| `atWorkTime` | number |  |
| `beforeWorkTime` | number |  |
| `desktimeTime` | number |  |
| `efficiency` | number |  |
| `email` | string |  |
| `group` | string |  |
| `groupId` | number |  |
| `id` | number |  |
| `isOnline` | boolean |  |
| `late` | boolean |  |
| `left` | boolean |  |
| `name` | string |  |
| `notes` | array<object> |  |
| `offlineTime` | number |  |
| `onlineTime` | number |  |
| `productiveTime` | number |  |
| `productivity` | number |  |
| `profileUrl` | string |  |
| `projects` | array<object> |  |
| `timezone` | string |  |
| `work_ends` | string |  |
| `work_starts` | string |  |

## Native endpoint

Through the native DeskTime API, this operation is `GET /employee/projects` (base URL `https://desktime.com/api/v2/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-projects.md) for the provider-specific parameters and requirements.

