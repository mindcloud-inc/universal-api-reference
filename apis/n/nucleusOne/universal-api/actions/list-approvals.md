# Nucleus One: List Approvals

Retrieves pending approvals from a Nucleus One project.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-approvals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-approvals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "Enter organizationId",
    "projectId": "Enter projectId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-approvals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "Enter organizationId",
      "projectId": "Enter projectId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization Example: `Enter organizationId`. |
| `projectId` | string | yes | ID of the project Example: `Enter projectId`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Pagination cursor. Leave empty to get the first page of results. Example: `Paste a cursor from a previous response`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AssetItemTags": [
        {}
      ],
      "AssignmentUserEmail": "ava@example.com",
      "AssignmentUserName": "Ava Chen",
      "CreatedOn": "2026-05-07T12:00:00.000Z",
      "DocumentCreatedByUserEmail": "ava@example.com",
      "DocumentCreatedByUserID": "string",
      "DocumentCreatedByUserName": "Ava Chen",
      "DocumentCreatedOn": "2026-05-07T12:00:00.000Z",
      "DocumentFileSize": 1,
      "DocumentIsSigned": true,
      "DocumentName": "Ava Chen",
      "DocumentPageCount": 1,
      "DocumentPreviewMetadata": [
        {}
      ],
      "ID": "string",
      "ItemAncestorIDs": [
        "string"
      ],
      "ItemCompletedByUserEmail": "ava@example.com",
      "ItemCompletedByUserID": "string",
      "ItemCompletedByUserName": "Ava Chen",
      "ItemCompletedOn": "2026-05-07T12:00:00.000Z",
      "ItemCreatedByUserEmail": "ava@example.com",
      "ItemCreatedByUserID": "string",
      "ItemCreatedByUserName": "Ava Chen",
      "ItemCreatedOn": "2026-05-07T12:00:00.000Z",
      "ItemDescription": "string",
      "ItemID": "string",
      "ItemName": "Ava Chen",
      "ItemParentName": "Ava Chen",
      "ItemPreviewMetadata": [
        {}
      ],
      "ItemType": "string",
      "OrganizationID": "string",
      "ProcessElementID": "string",
      "ProcessElementName": "Ava Chen",
      "ProcessID": "string",
      "ProcessName": "Ava Chen",
      "ProjectID": "string",
      "ProjectName": "Ava Chen",
      "ReceivedFromEmail": "ava@example.com",
      "ReceivedFromName": "Ava Chen",
      "ReceivedFromResult": "string",
      "Result": "string",
      "Tags": [
        "string"
      ],
      "TaskDueOn": "2026-05-07T12:00:00.000Z",
      "ThumbnailUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AssetItemTags` | array<object> |  |
| `AssignmentUserEmail` | string |  |
| `AssignmentUserName` | string |  |
| `CreatedOn` | date |  |
| `DocumentCreatedByUserEmail` | string |  |
| `DocumentCreatedByUserID` | string |  |
| `DocumentCreatedByUserName` | string |  |
| `DocumentCreatedOn` | date |  |
| `DocumentFileSize` | number |  |
| `DocumentIsSigned` | boolean |  |
| `DocumentName` | string |  |
| `DocumentPageCount` | number |  |
| `DocumentPreviewMetadata` | array<object> |  |
| `ID` | string |  |
| `ItemAncestorIDs` | array<string> |  |
| `ItemCompletedByUserEmail` | string |  |
| `ItemCompletedByUserID` | string |  |
| `ItemCompletedByUserName` | string |  |
| `ItemCompletedOn` | date |  |
| `ItemCreatedByUserEmail` | string |  |
| `ItemCreatedByUserID` | string |  |
| `ItemCreatedByUserName` | string |  |
| `ItemCreatedOn` | date |  |
| `ItemDescription` | string |  |
| `ItemID` | string |  |
| `ItemName` | string |  |
| `ItemParentName` | string |  |
| `ItemPreviewMetadata` | array<object> |  |
| `ItemType` | string |  |
| `OrganizationID` | string |  |
| `ProcessElementID` | string |  |
| `ProcessElementName` | string |  |
| `ProcessID` | string |  |
| `ProcessName` | string |  |
| `ProjectID` | string |  |
| `ProjectName` | string |  |
| `ReceivedFromEmail` | string |  |
| `ReceivedFromName` | string |  |
| `ReceivedFromResult` | string |  |
| `Result` | string |  |
| `Tags` | array<string> |  |
| `TaskDueOn` | date |  |
| `ThumbnailUrl` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizations/:organizationId/projects/:projectId/approvals` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-approvals.md) for the provider-specific parameters and requirements.

