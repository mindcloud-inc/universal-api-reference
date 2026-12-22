# Jodoo: Get Workflow Instance



```
POST https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/get-workflow-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jodoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/get-workflow-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "instanceId": "63ff32d918fbc20007a4a082",
    "tasksType": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/get-workflow-instance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "instanceId": "63ff32d918fbc20007a4a082",
      "tasksType": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `instanceId` | string | yes | Workflow instance ID, which is the same value as the workflow record data ID. Example: `63ff32d918fbc20007a4a082`. |
| `tasksType` | number | yes | Type of embedded task data to return. Use `0` to omit tasks or `1` to return all workflow tasks. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "createTime": "2026-05-07T12:00:00.000Z",
      "creator": {
        "departments": [
          1
        ],
        "name": "Ava Chen",
        "status": 1,
        "type": 1,
        "username": "Ava Chen"
      },
      "finishTime": "2026-05-07T12:00:00.000Z",
      "formId": "string",
      "formTitle": "string",
      "instanceId": "string",
      "status": 1,
      "tasks": [
        {
          "appId": "string",
          "assignee": {
            "departments": [
              1
            ],
            "name": "Ava Chen",
            "status": 1,
            "type": 1,
            "username": "Ava Chen"
          },
          "createAction": "string",
          "createTime": "2026-05-07T12:00:00.000Z",
          "creator": {
            "departments": [
              1
            ],
            "name": "Ava Chen",
            "status": 1,
            "type": 1,
            "username": "Ava Chen"
          },
          "finishAction": "string",
          "finishTime": "2026-05-07T12:00:00.000Z",
          "flowId": 1,
          "flowName": "Ava Chen",
          "formId": "string",
          "formTitle": "string",
          "instanceId": "string",
          "status": 1,
          "taskId": "string",
          "title": "string",
          "url": "https://example.com"
        }
      ],
      "updateTime": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `createTime` | date |  |
| `creator.departments[]` | number |  |
| `creator.name` | string |  |
| `creator.status` | number |  |
| `creator.type` | number |  |
| `creator.username` | string |  |
| `finishTime` | date |  |
| `formId` | string |  |
| `formTitle` | string |  |
| `instanceId` | string |  |
| `status` | number |  |
| `tasks[].appId` | string |  |
| `tasks[].assignee.departments[]` | number |  |
| `tasks[].assignee.name` | string |  |
| `tasks[].assignee.status` | number |  |
| `tasks[].assignee.type` | number |  |
| `tasks[].assignee.username` | string |  |
| `tasks[].createAction` | string |  |
| `tasks[].createTime` | date |  |
| `tasks[].creator.departments[]` | number |  |
| `tasks[].creator.name` | string |  |
| `tasks[].creator.status` | number |  |
| `tasks[].creator.type` | number |  |
| `tasks[].creator.username` | string |  |
| `tasks[].finishAction` | string |  |
| `tasks[].finishTime` | date |  |
| `tasks[].flowId` | number |  |
| `tasks[].flowName` | string |  |
| `tasks[].formId` | string |  |
| `tasks[].formTitle` | string |  |
| `tasks[].instanceId` | string |  |
| `tasks[].status` | number |  |
| `tasks[].taskId` | string |  |
| `tasks[].title` | string |  |
| `tasks[].url` | string |  |
| `updateTime` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Jodoo API, this operation is `POST https://api.jodoo.com/api/v6/workflow/instance/get` (base URL `https://api.jodoo.com/api/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-instance.md) for the provider-specific parameters and requirements.

