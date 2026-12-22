# Leantime: Get Ticket



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.id` | number | yes | The ticket ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptanceCriteria": "string",
      "allTickets": {},
      "bookedHours": {},
      "children": {},
      "clientName": {},
      "date": "string",
      "dateToFinish": "string",
      "dependingTicketId": 1,
      "description": "string",
      "doneTickets": {},
      "editFrom": "string",
      "editorFirstname": {},
      "editorId": "string",
      "editorLastname": {},
      "editorProfileId": {},
      "editTo": "string",
      "headline": "string",
      "hourRemaining": 1,
      "id": 1,
      "milestoneColor": {},
      "milestoneHeadline": {},
      "milestoneid": 1,
      "modified": {},
      "parentHeadline": {},
      "percentDone": {},
      "planHours": 1,
      "priority": "string",
      "projectDescription": "string",
      "projectId": 1,
      "projectName": "Ava Chen",
      "sortIndex": {},
      "sprint": 1,
      "status": 1,
      "storypoints": 1,
      "tags": "string",
      "timeFrom": {},
      "timelineDate": {},
      "timelineDateToFinish": {},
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
| `children` | object |  |
| `clientName` | object |  |
| `date` | string |  |
| `dateToFinish` | string |  |
| `dependingTicketId` | number |  |
| `description` | string |  |
| `doneTickets` | object |  |
| `editFrom` | string |  |
| `editorFirstname` | object |  |
| `editorId` | string |  |
| `editorLastname` | object |  |
| `editorProfileId` | object |  |
| `editTo` | string |  |
| `headline` | string |  |
| `hourRemaining` | number |  |
| `id` | number |  |
| `milestoneColor` | object |  |
| `milestoneHeadline` | object |  |
| `milestoneid` | number |  |
| `modified` | object |  |
| `parentHeadline` | object |  |
| `percentDone` | object |  |
| `planHours` | number |  |
| `priority` | string |  |
| `projectDescription` | string |  |
| `projectId` | number |  |
| `projectName` | string |  |
| `sortIndex` | object |  |
| `sprint` | number |  |
| `status` | number |  |
| `storypoints` | number |  |
| `tags` | string |  |
| `timeFrom` | object |  |
| `timelineDate` | object |  |
| `timelineDateToFinish` | object |  |
| `timeTo` | object |  |
| `timeToFinish` | object |  |
| `type` | string |  |
| `url` | object |  |
| `userFirstname` | string |  |
| `userId` | number |  |
| `userLastname` | string |  |

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket.md) for the provider-specific parameters and requirements.

