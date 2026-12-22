# Productive.io: Get Task

Retrieves a task from your Productive.io account.

```
POST https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productive.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Productive resource ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "billableTime": "string",
        "blockingDependencyCount": 1,
        "closed": true,
        "closedAt": "string",
        "createdAt": "string",
        "creationMethodId": 1,
        "customFields": "string",
        "deletedAt": "string",
        "description": "string",
        "dueDate": "string",
        "dueTime": "string",
        "emailKey": "ava@example.com",
        "initialEstimate": "string",
        "lastActivityAt": "string",
        "linkedDependencyCount": 1,
        "number": "string",
        "openSubtaskCount": "string",
        "openTodoCount": "string",
        "placement": 1,
        "private": true,
        "remainingTime": "string",
        "repeatOnDate": "string",
        "repeatOnInterval": "string",
        "repeatOnMonthday": "string",
        "repeatOnWeekday": [
          "string"
        ],
        "repeatOriginId": "string",
        "repeatScheduleId": "string",
        "startDate": "string",
        "subtaskCount": "string",
        "subtaskPlacement": "string",
        "tagList": [
          "string"
        ],
        "taskDependencyCount": 1,
        "taskNumber": "string",
        "title": "string",
        "todoAssigneeIds": [
          "string"
        ],
        "todoCount": "string",
        "typeId": 1,
        "updatedAt": "string",
        "waitingOnDependencyCount": 1,
        "workedTime": "string"
      },
      "id": "string",
      "relationships": {
        "assignee": {
          "meta": {
            "included": true
          }
        },
        "attachments": {
          "meta": {
            "included": true
          }
        },
        "creator": {
          "meta": {
            "included": true
          }
        },
        "customFieldAttachments": {
          "meta": {
            "included": true
          }
        },
        "customFieldPeople": {
          "meta": {
            "included": true
          }
        },
        "lastActor": {
          "meta": {
            "included": true
          }
        },
        "organization": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "parentTask": {
          "meta": {
            "included": true
          }
        },
        "project": {
          "meta": {
            "included": true
          }
        },
        "repeatedTask": {
          "meta": {
            "included": true
          }
        },
        "taskList": {
          "meta": {
            "included": true
          }
        },
        "templateObject": {
          "meta": {
            "included": true
          }
        },
        "workflowStatus": {
          "meta": {
            "included": true
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.billableTime` | string |  |
| `attributes.blockingDependencyCount` | number |  |
| `attributes.closed` | boolean |  |
| `attributes.closedAt` | string |  |
| `attributes.createdAt` | string |  |
| `attributes.creationMethodId` | number |  |
| `attributes.customFields` | string |  |
| `attributes.deletedAt` | string |  |
| `attributes.description` | string |  |
| `attributes.dueDate` | string |  |
| `attributes.dueTime` | string |  |
| `attributes.emailKey` | string |  |
| `attributes.initialEstimate` | string |  |
| `attributes.lastActivityAt` | string |  |
| `attributes.linkedDependencyCount` | number |  |
| `attributes.number` | string |  |
| `attributes.openSubtaskCount` | string |  |
| `attributes.openTodoCount` | string |  |
| `attributes.placement` | number |  |
| `attributes.private` | boolean |  |
| `attributes.remainingTime` | string |  |
| `attributes.repeatOnDate` | string |  |
| `attributes.repeatOnInterval` | string |  |
| `attributes.repeatOnMonthday` | string |  |
| `attributes.repeatOnWeekday` | array<string> |  |
| `attributes.repeatOriginId` | string |  |
| `attributes.repeatScheduleId` | string |  |
| `attributes.startDate` | string |  |
| `attributes.subtaskCount` | string |  |
| `attributes.subtaskPlacement` | string |  |
| `attributes.tagList` | array<string> |  |
| `attributes.taskDependencyCount` | number |  |
| `attributes.taskNumber` | string |  |
| `attributes.title` | string |  |
| `attributes.todoAssigneeIds` | array<string> |  |
| `attributes.todoCount` | string |  |
| `attributes.typeId` | number |  |
| `attributes.updatedAt` | string |  |
| `attributes.waitingOnDependencyCount` | number |  |
| `attributes.workedTime` | string |  |
| `id` | string |  |
| `relationships.assignee.meta.included` | boolean |  |
| `relationships.attachments.meta.included` | boolean |  |
| `relationships.creator.meta.included` | boolean |  |
| `relationships.customFieldAttachments.meta.included` | boolean |  |
| `relationships.customFieldPeople.meta.included` | boolean |  |
| `relationships.lastActor.meta.included` | boolean |  |
| `relationships.organization.data.id` | string |  |
| `relationships.organization.data.type` | string |  |
| `relationships.parentTask.meta.included` | boolean |  |
| `relationships.project.meta.included` | boolean |  |
| `relationships.repeatedTask.meta.included` | boolean |  |
| `relationships.taskList.meta.included` | boolean |  |
| `relationships.templateObject.meta.included` | boolean |  |
| `relationships.workflowStatus.meta.included` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Productive.io API, this operation is `GET /tasks/{{id}}` (base URL `https://api.productive.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

