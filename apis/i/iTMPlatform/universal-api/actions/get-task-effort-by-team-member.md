# ITM Platform: Get Task Effort by Team Member



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-effort-by-team-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-effort-by-team-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-task-effort-by-team-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |
| `taskId` | string | yes | The ITM Platform task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {},
      "efforts": {},
      "isAutomaticActualEffortAccepted": true,
      "isOverload": true,
      "isPECGeneratedByTask": true,
      "overloadDate": "string",
      "taskUserId": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | object |  |
| `efforts` | object |  |
| `isAutomaticActualEffortAccepted` | boolean |  |
| `isOverload` | boolean |  |
| `isPECGeneratedByTask` | boolean |  |
| `overloadDate` | string |  |
| `taskUserId` | number |  |
| `user` | object |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /project/{ProjectId}/task/{TaskId}/effortbyteammember` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-effort-by-team-member.md) for the provider-specific parameters and requirements.

