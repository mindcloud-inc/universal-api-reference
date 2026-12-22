# Formitize: Get Task

Retrieves a task from Formitize.

```
POST https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formitize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-task/run', {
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
| `id` | string | no | Formitize task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedTo": 1,
      "attachments": [
        {}
      ],
      "createdBy": 1,
      "dateCreated": 1,
      "dateModified": 1,
      "description": "string",
      "dueDate": 1,
      "id": 1,
      "relatedTo": {},
      "status": 1,
      "tags": [
        "string"
      ],
      "taskType": "string",
      "title": "string",
      "workflow": [
        {}
      ],
      "workflowID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | number |  |
| `attachments` | array<object> |  |
| `createdBy` | number |  |
| `dateCreated` | number |  |
| `dateModified` | number |  |
| `description` | string |  |
| `dueDate` | number |  |
| `id` | number |  |
| `relatedTo` | object |  |
| `status` | number |  |
| `tags` | array<string> |  |
| `taskType` | string |  |
| `title` | string |  |
| `workflow` | array<object> |  |
| `workflowID` | number |  |

## Native endpoint

Through the native Formitize API, this operation is `GET /crm/task/:id` (base URL `https://service.formitize.com/api/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

