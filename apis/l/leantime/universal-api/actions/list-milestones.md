# Leantime: List Milestones



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-milestones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-milestones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.searchCriteria.currentProject": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-milestones/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.searchCriteria.currentProject": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.searchCriteria.currentProject` | number | yes | List milestones for this project. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.sortBy` | string | no | Milestone sort mode. Default: `standard`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptanceCriteria": "string",
      "allTickets": {},
      "bookedHours": {},
      "clientName": {},
      "collaborators": {},
      "date": "string",
      "dateToFinish": "string",
      "dependingTicketId": 1,
      "description": "string",
      "doneTickets": {},
      "editFrom": "string",
      "editorFirstname": "Ava",
      "editorId": "string",
      "editorLastname": "Chen",
      "editorProfileId": "string",
      "editTo": "string",
      "headline": "string",
      "hourRemaining": 1,
      "id": 1,
      "milestoneColor": "string",
      "milestoneHeadline": "string",
      "milestoneid": 1,
      "modified": {},
      "parentHeadline": "string",
      "percentDone": {},
      "planHours": 1,
      "priority": "string",
      "projectDescription": {},
      "projectId": 1,
      "projectName": "Ava Chen",
      "sortIndex": 1,
      "sprint": 1,
      "status": 1,
      "storypoints": 1,
      "tags": "string",
      "timeFrom": {},
      "timelineDate": "string",
      "timelineDateToFinish": "string",
      "timeTo": {},
      "timeToFinish": {},
      "type": "string",
      "url": {},
      "userFirstname": "Ava",
      "userId": 1,
      "userLastname": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptanceCriteria` | string |  |
| `allTickets` | object |  |
| `bookedHours` | object |  |
| `clientName` | object |  |
| `collaborators` | object |  |
| `date` | string |  |
| `dateToFinish` | string |  |
| `dependingTicketId` | number |  |
| `description` | string |  |
| `doneTickets` | object |  |
| `editFrom` | string |  |
| `editorFirstname` | string |  |
| `editorId` | string |  |
| `editorLastname` | string |  |
| `editorProfileId` | string |  |
| `editTo` | string |  |
| `headline` | string |  |
| `hourRemaining` | number |  |
| `id` | number |  |
| `milestoneColor` | string |  |
| `milestoneHeadline` | string |  |
| `milestoneid` | number |  |
| `modified` | object |  |
| `parentHeadline` | string |  |
| `percentDone` | object |  |
| `planHours` | number |  |
| `priority` | string |  |
| `projectDescription` | object |  |
| `projectId` | number |  |
| `projectName` | string |  |
| `sortIndex` | number |  |
| `sprint` | number |  |
| `status` | number |  |
| `storypoints` | number |  |
| `tags` | string |  |
| `timeFrom` | object |  |
| `timelineDate` | string |  |
| `timelineDateToFinish` | string |  |
| `timeTo` | object |  |
| `timeToFinish` | object |  |
| `type` | string |  |
| `url` | object |  |
| `userFirstname` | string |  |
| `userId` | number |  |
| `userLastname` | string |  |

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-milestones.md) for the provider-specific parameters and requirements.

