# actiTIME: Get User Work Assignments

Retrieves a user's work assignments from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-work-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-work-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-work-assignments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | User ID or username. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allScope": true,
      "customerIds": [
        1
      ],
      "projectIds": [
        1
      ],
      "taskIds": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allScope` | boolean | Whether the user is assigned all customers, projects, and tasks. |
| `customerIds` | array<number> | Assigned customer identifiers. |
| `projectIds` | array<number> | Assigned project identifiers. |
| `taskIds` | array<number> | Assigned task identifiers. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /users/:uid/workAssignments` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-work-assignments.md) for the provider-specific parameters and requirements.

