# SWELLEnterprise: Request Changes On Project Approval

Requests changes on a project approval in SWELLEnterprise.

```
POST https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/request-changes-on-project-approval/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SWELLEnterprise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/request-changes-on-project-approval/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "approvalId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/request-changes-on-project-approval/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "approvalId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | The ID of the project. |
| `approvalId` | number | yes | The ID of the approval. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approved_at": "2026-05-07T12:00:00.000Z",
      "approver_user_id": 1,
      "approver": {
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen"
      },
      "comments": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "project_id": 1,
      "rejected_at": "2026-05-07T12:00:00.000Z",
      "requested_by_user_id": 1,
      "requested_by": {
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen"
      },
      "status": "string",
      "tenant_id": 1,
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approved_at` | date |  |
| `approver_user_id` | number |  |
| `approver.email` | string |  |
| `approver.id` | number |  |
| `approver.name` | string |  |
| `comments` | string |  |
| `created_at` | date |  |
| `id` | number |  |
| `project_id` | number |  |
| `rejected_at` | date |  |
| `requested_by_user_id` | number |  |
| `requested_by.email` | string |  |
| `requested_by.id` | number |  |
| `requested_by.name` | string |  |
| `status` | string |  |
| `tenant_id` | number |  |
| `type` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native SWELLEnterprise API, this operation is `POST /projects/projects/:project_id/approvals/:approval_id/request-changes` (base URL `https://dashboard.swellsystem.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-changes-on-project-approval.md) for the provider-specific parameters and requirements.

