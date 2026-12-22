# Timizer: List Team Activity Reports

Retrieves team activity reports from Timizer.

```
POST https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-activity-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-activity-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-activity-reports/run', {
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
| `clientId` | string | no | ID of the client. |
| `missionId` | string | no | ID of the mission. |
| `month` | string | no | The target month. Year must also be present. |
| `since` | string | no | A unix timestamp. Only the ActivityReports with year and month greater than or equal to the given timestamp will be returned. |
| `teamId` | string | no | ID of the team. |
| `workflowStepName` | string | no | Filter by workflow step name. Can be set multiple times. |
| `year` | string | no | The target year. Month must also be present. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client": {},
      "clientContact": {},
      "comment": "string",
      "contracted": {},
      "contractedContact": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "hasAvailableTags": true,
      "hasDocuments": true,
      "hasExpenseReports": true,
      "hasInvoices": true,
      "id": 1,
      "isProcessed": true,
      "mission": {},
      "month": 1,
      "note": "string",
      "pennylaneInvoiceId": 1,
      "qontoInvoiceId": 1,
      "rating": 1,
      "shareable": true,
      "teamId": 1,
      "tiimeInvoiceId": 1,
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {},
      "workDays": [
        {}
      ],
      "workflowStepName": "Ava Chen",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | object |  |
| `clientContact` | object |  |
| `comment` | string |  |
| `contracted` | object |  |
| `contractedContact` | object |  |
| `createdAt` | date |  |
| `hasAvailableTags` | boolean |  |
| `hasDocuments` | boolean |  |
| `hasExpenseReports` | boolean |  |
| `hasInvoices` | boolean |  |
| `id` | number |  |
| `isProcessed` | boolean |  |
| `mission` | object |  |
| `month` | number |  |
| `note` | string |  |
| `pennylaneInvoiceId` | number |  |
| `qontoInvoiceId` | number |  |
| `rating` | number |  |
| `shareable` | boolean |  |
| `teamId` | number |  |
| `tiimeInvoiceId` | number |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `user` | object |  |
| `workDays` | array<object> |  |
| `workflowStepName` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Timizer API, this operation is `GET /app/admin-teams/:teamId/activity-reports` (base URL `https://api.timizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-activity-reports.md) for the provider-specific parameters and requirements.

