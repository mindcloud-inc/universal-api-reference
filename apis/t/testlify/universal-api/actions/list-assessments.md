# Testlify: List Assessments

Retrieves assessments from Testlify with optional filters and pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `query` | string | no | Search query string. |
| `groupName` | string | no | Group name to filter assessments. |
| `workspaceLabelTitle` | string | no | Workspace label title. |
| `isActive` | boolean | no | Filter active assessments. |
| `isArchived` | boolean | no | Filter archived assessments. |
| `isEditable` | boolean | no | Filter editable assessments. |
| `isDraft` | boolean | no | Filter draft assessments. |
| `sortBy` | string | no | Column name to sort by. |
| `sortOrder` | string | no | Sort order. |
| `limit` | number | no | Number of items to return. |
| `skip` | number | no | Number of items to skip. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessmentId": "string",
      "assessmentStatus": "string",
      "assessmentTitle": "string",
      "created": "string",
      "createdBy": "string",
      "groupName": "Ava Chen",
      "isArchived": true,
      "jobRoleId": "string",
      "publicInviteLink": "https://example.com",
      "totalCandidateCount": 1,
      "totalCompleted": 1,
      "totalInProgress": 1,
      "totalInvited": 1,
      "totalRejected": 1,
      "userId": "string",
      "workspaceLabel": [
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
| `assessmentId` | string |  |
| `assessmentStatus` | string |  |
| `assessmentTitle` | string |  |
| `created` | string |  |
| `createdBy` | string |  |
| `groupName` | string |  |
| `isArchived` | boolean |  |
| `jobRoleId` | string |  |
| `publicInviteLink` | string |  |
| `totalCandidateCount` | number |  |
| `totalCompleted` | number |  |
| `totalInProgress` | number |  |
| `totalInvited` | number |  |
| `totalRejected` | number |  |
| `userId` | string |  |
| `workspaceLabel` | array<string> |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/assessment` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assessments.md) for the provider-specific parameters and requirements.

