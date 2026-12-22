# Kite Suite: Get completed sprints by projectID.



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-completed-sprints-by-project-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-completed-sprints-by-project-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-completed-sprints-by-project-id/run', {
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
| `projectid` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "duration": 1,
      "endDate": "string",
      "id": "string",
      "project": {},
      "sprintGoal": "string",
      "sprintName": "Ava Chen",
      "startDate": "string",
      "tasks": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string | Sprint creator User ID |
| `duration` | number | Duration of sprint(in week) |
| `endDate` | string | End Date of sprint |
| `id` | string | The auto-generated id of the sprint. |
| `project` | object |  |
| `sprintGoal` | string | Sprint Goal. |
| `sprintName` | string | Name of sprint |
| `startDate` | string | Start Date of sprint |
| `tasks` | array |  |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/sprint/completed/project/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-completed-sprints-by-project-id.md) for the provider-specific parameters and requirements.

