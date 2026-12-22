# OfficeClip: List Workflow Summaries

Retrieves workflow summaries from OfficeClip.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-workflow-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeClip `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-workflow-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "string",
    "entityId": "string",
    "stageId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-workflow-summaries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "string",
      "entityId": "string",
      "stageId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes | Required OfficeClip workflow entity type token. |
| `entityId` | string | yes | Required OfficeClip workflow entity serial id. |
| `stageId` | number | yes | Required OfficeClip workflow stage id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approveToUserId": {},
      "entityId": "string",
      "entityType": "string",
      "password": {},
      "rejectToUserId": {},
      "stageId": 1,
      "submitToUserId": {},
      "workflowType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approveToUserId` | object |  |
| `entityId` | string |  |
| `entityType` | string |  |
| `password` | object |  |
| `rejectToUserId` | object |  |
| `stageId` | number |  |
| `submitToUserId` | object |  |
| `workflowType` | string |  |

## Native endpoint

Through the native OfficeClip API, this operation is `GET /api/workflow-summary` (base URL `https://app.officeclip.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workflow-summaries.md) for the provider-specific parameters and requirements.

