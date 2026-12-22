# DoneDone: Get Task History

Retrieves task history from DoneDone.

```
POST https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/get-task-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DoneDone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/get-task-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "projectId": 1,
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/get-task-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "projectId": 1,
      "taskId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | DoneDone account ID. |
| `projectId` | number | yes | DoneDone internal project ID. |
| `taskId` | number | yes | DoneDone task ID. |
| `sort` | string | no | Sort direction for task history. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "canEdit": true,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "createdOnEpochTime": "2026-05-07T12:00:00.000Z",
      "creator": {
        "email": "ava@example.com",
        "id": 1,
        "isGuest": true,
        "name": "Ava Chen",
        "photoUrl": "https://example.com"
      },
      "description": "string",
      "hasViewed": true,
      "id": 1,
      "isEdited": true,
      "taskEventTypeID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `canEdit` | boolean |  |
| `createdOn` | date |  |
| `createdOnEpochTime` | date |  |
| `creator.email` | string |  |
| `creator.id` | number |  |
| `creator.isGuest` | boolean |  |
| `creator.name` | string |  |
| `creator.photoUrl` | string |  |
| `description` | string |  |
| `hasViewed` | boolean |  |
| `id` | number |  |
| `isEdited` | boolean |  |
| `taskEventTypeID` | number |  |

## Native endpoint

Through the native DoneDone API, this operation is `GET /:account_id/internal-projects/:internal_project_id/tasks/:task_id/history` (base URL `https://2.donedone.com/public-api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-history.md) for the provider-specific parameters and requirements.

