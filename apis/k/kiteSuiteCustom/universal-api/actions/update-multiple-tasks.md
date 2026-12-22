# Kite Suite: update multiple tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-multiple-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-multiple-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {},
    "projectID": "string",
    "tasks[]": [
      "string"
    ],
    "assigneeId": "string",
    "epic": "string",
    "sprint": "string",
    "dueDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-multiple-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {},
      "projectID": "string",
      "tasks[]": ["string"],
      "assigneeId": "string",
      "epic": "string",
      "sprint": "string",
      "dueDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | yes | Request body |
| `projectID` | string | yes |  |
| `tasks[]` | array | yes |  |
| `assigneeId` | string | yes |  |
| `epic` | string | yes |  |
| `sprint` | string | yes |  |
| `dueDate` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "activity": [
        "string"
      ],
      "assigneeID": "string",
      "attachment": "string",
      "customFields": [
        "string"
      ],
      "description": "string",
      "dueDate": "string",
      "epic": "string",
      "flag": true,
      "isSubTask": true,
      "issueType": "string",
      "isTrashed": true,
      "labels": [
        "string"
      ],
      "linkIssues": [
        "https://example.com"
      ],
      "listID": "string",
      "parentTask": "string",
      "priority": "string",
      "projectID": "string",
      "reporter": "string",
      "SN": "string",
      "sprint": "string",
      "storyPointEstimate": 1,
      "subTask": [
        "string"
      ],
      "summary": "string",
      "voted": [
        "string"
      ],
      "watched": [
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
| `_id` | string | ID of the task |
| `activity` | array | activity of task |
| `assigneeID` | string | assignee to task |
| `attachment` | string | array of attachment |
| `customFields` | array | custom fields of task |
| `description` | string | Description of task |
| `dueDate` | string | due date of the task |
| `epic` | string | epic id of the task |
| `flag` | boolean | flag of this task |
| `isSubTask` | boolean |  |
| `issueType` | string | Issue type like epic,story,task,bug |
| `isTrashed` | boolean | trash status of this task |
| `labels` | array | labels of this task |
| `linkIssues` | array | link of task |
| `listID` | string | List ID of project |
| `parentTask` | string | parent task id of the task |
| `priority` | string | Priority like high,medium,low,none |
| `projectID` | string | project ID of project |
| `reporter` | string | reporter of the this task |
| `SN` | string | Serial Number of the task |
| `sprint` | string | Sprint of this task |
| `storyPointEstimate` | number | estimation of this task |
| `subTask` | array | array of sub task |
| `summary` | string | summary of task |
| `voted` | array | array of voted user |
| `watched` | array | array of wached user |

## Native endpoint

Through the native Kite Suite API, this operation is `POST /api/v1/task/multiple` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-multiple-tasks.md) for the provider-specific parameters and requirements.

